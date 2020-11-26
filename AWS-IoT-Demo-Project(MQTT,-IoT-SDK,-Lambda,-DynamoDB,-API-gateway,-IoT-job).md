For this page, it shows how a "typical" IoT framework working.
It uses AWS IoT SDK, MQTT, Json, Lambda, DynamoDB, API gateway, IoT core, IoT job
Below diagram shows how it works:  
```
+-------------+     +----------------+
|             |     |                |
|   IoT SDK   +---->+ AWS IoT core   |                       +-------------+
|             |     |                |   +--------------+    |             |
+-------------+     +----------------+---+ lambda       +----> DynamoDB    |
                                         |              |    |             |
+-------------+     +----------------+   |              +<---+             |
|             |     |                +<--+              |    +-------------+
| browser     +<----+ API gateway    |   +--------------+
+-------------+     +----------------+
```
First add thing named `test_device` to AWS IoT console.
# Publish data 
1) a device or PC running the AWS IoT SDK (C/python etc) which publish the MQTT topic to AWS IoT core.
From IoT C SDK, adding a Json topic to report the temperature for example. The other setting is in page how to set up SDK, including the certitificates.
`                time_t seconds= time(NULL);

		sprintf(cPayload, "{\"Epoch\" : %d, \"temperature\" : %d }",seconds,  i++);

		paramsQOS0.payloadLen = strlen(cPayload);

		rc = aws_iot_mqtt_publish(&client, "sdkTest/sub", 11, &paramsQOS0);`
2) From AWS IoT core, create a thing, and create a rule `SELECT * FROM 'sdkTest/sub'`, set the rule action as Lambda function call `test_lambda`. So all topic of `sdkTest/sub` will route to this lambda.
3) In lambda `test_lambda`, add code to handle the MQTT topic. It will decode the json payload and insert a record to dynamoDB. 
```
def lambda_handler(event, context):

    client = boto3.client('iot-data', region_name='xxx')

    message=json.loads(json.dumps(event))

    dynamodb = boto3.client('dynamodb')

    if 'temperature' in message:      

        dynamodb.put_item(TableName='sdktesting', Item={

            'epoch':{'N': str(message['Epoch'])} , 

            'temperature': {'N': str(message['temperature']) }

            })
```
4) create a dynamoDB table named `sdktesting`. Set the primary partition key as `epoch` (Number).
# Retrieve data 
5) create an API gateway REST API name `testAPI` to access the temperature data, adding GET and POST(for job) method. Set the handling of the REST API to lambda function `test_lambda`
6) add code in lambda function to handle the HTTP request. It will return latest 20 seconds data from DynamoDB table `sdktesting` as Json format. 
```
        cur=int(time.time())-20
        dynamodb = boto3.resource('dynamodb')
        table = dynamodb.Table('sdktesting')
        dbresponse=table.scan(TableName='sdktesting',FilterExpression=Attr('epoch').gt(cur) )
        response = {
        "statusCode": 200,
        "headers": {},
        "body": json.dumps({
            "temperature": str(dbresponse['Items'])
        })
            
        }
        return response
```
7) using curl to get the GET method to get latest 20 records. `curl https://xxx.amazonaws.com/test`, it can get some results like below
```
 curl https://xxx.amazonaws.com
{"statusCode": 200, "headers": {}, "body": "{\"temperature\": \"[{'epoch': Decimal('1606371148'), 'temperature': Decimal('0')}, {'epoch': Decimal('1606371152'), 'temperature': Decimal('4')}, {'epoch': Decimal('1606371151'), 'temperature': Decimal('3')}, {'epoch': Decimal('1606371149'), 'temperature': Decimal('1')}, {'epoch': Decimal('1606371150'), 'temperature': Decimal('2')}]\"}"}
```
The browser can use jquery to parse the Json output and display as web page.
# IoT Job
A major benefit to use AWS IoT is the IoT job. It can send down the tasks like changing configure etc to device. In this example, I will show how to send down a job to device. The job is sending down when user click the web page like changing the configuration. The the API getway will handle this change, and route the Job request to lambda. Lambda will actual send down job to device via IoT job interface.
8) Adding a POST method to `testAPI` and set the destination to lambda function  `test_lambda`. 
9) change lambda function  `test_lambda` to handle this POST, then send the job to IoT device `test_device`.
```
    elif 'job' in message:      
        client = boto3.client('iot')
        jobresponse = client.create_job(
            jobId=message['job'],
            targets=[
                'arn:aws:iot:xxx:thing/test_device',
            ],
            document="{\"operation\":\"changeConfigure\"}",
            description='job created from Lambda',
            targetSelection='SNAPSHOT'
        )
        response = {
        "statusCode": 200,
        "headers": {},
        "body": json.dumps({
            "job": message['job']
        })
            
        }
        return response
```
10) Test the job from curl 
```
curl -X POST -d "{\"job\":t12345}" https://xxx.amazonaws.com/test
the device success to get the Job

jobId: t12345
jobDocument: {"operation":"changeConfigure"}
pub:$aws/things/test_device/jobs/t12345/update
{"status":"SUCCEEDED","statusDetails":{"exampleDetail":"a value appropriate for your successful job"}}

```
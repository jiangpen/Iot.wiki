For this page, it shows how a "typical" IoT working.
Below diagram shows how it works:  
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

1) a device or PC running the AWS IoT SDK (C/python etc) which publish the MQTT topic to AWS IoT core.
From IoT C SDK, adding a Json topic to report the temperature for example. The other setting is in page how to set up SDK, including the certitificates.
`                time_t seconds= time(NULL);
		sprintf(cPayload, "{\"Epoch\" : %d, \"temperature\" : %d }",seconds,  i++);
		paramsQOS0.payloadLen = strlen(cPayload);
		rc = aws_iot_mqtt_publish(&client, "sdkTest/sub", 11, &paramsQOS0);`
2) From AWS IoT core, create a thing, and create a rule `SELECT * FROM 'sdkTest/sub'`, set the rule action as Lambda function call `test_lambda`. So all topic of `sdkTest/sub` will route to this lambda.
3) In lambda `test_lambda`, add code to handle the MQTT topic. It will decode the json payload and insert a record to dynamoDB. 
`def lambda_handler(event, context):
    client = boto3.client('iot-data', region_name='xxx')
    message=json.loads(json.dumps(event))
    dynamodb = boto3.client('dynamodb')
    if 'temperature' in message:      
        dynamodb.put_item(TableName='sdktesting', Item={
            'epoch':{'N': str(message['Epoch'])} , 
            'temperature': {'N': str(message['temperature']) }
            })`
4) create a dynamoDB table named `sdktesting`. Set the primary partition key as epoch (Number).
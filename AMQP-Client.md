## Import AMQP Client

```javascript
var AmqpClient = require('spacebunny').AmqpClient;
```

## Connection parameters

Prerequisites: you must have created a device through the Space Bunny's web interface. You also have at least one enabled channel, e.g. 'data' (name is not mandatory, but we'll use this for our example). See our [Getting Started]() for a quick introduction to Space Bunny's base concepts.
Once everything is set up get your device's API key from Space Bunny's web application: on the web interface, go to devices section and create or pick an existing device. Click on the 'SHOW CONFIGURATION' link, copy the API key and substitute it here:

```javascript
var connectionParams = { apiKey: 'your-api-key' };
```

You can also provide the endpointUrl key to use a different endpoint, default points to our [Demo Application](http://api.demo.spacebunny.io).

You can also provide full manual configuration, all information can be retrieved from the 'SHOW CONFIGURATION' view on Space Bunny web interface. With the following configuration the SDK will not contact the endpoint for configurations.

```javascript
var connectionParams = {
  deviceId: 'device-id',
  secret: 'device-secret',
  host: 'hostname',
  port: 5672, // default for AMQP
  vhost: 'organization-id',
  channels: [ 'data', 'alarms' ]
};
```

### Secure connection

If you want to connect using an encrypted channel, you must enable SSL and provide the client and CA certificates path.

```javascript
var connectionParams = {
  apiKey: 'your-api-key',
  ssl: true,
  ca: '/path/to/ca_certificate.pem',
  cert: '/path/to/client_certificate.pem',
  key: '/path/to/client_key.pem'
};
```

## Instantiate the client

```javascript
var amqpClient = new AmqpClient(connectionParams);
```

At this point the SDK is auto-configured and ready to use. Configurations are automatically fetched by the SDK.

## Receive messages

When a message is sent on the inbox channel of the current device, the `callback` function will be called.

```javascript
// callback called when a message is received
var messageCallback = function(content, field, properties) {
  console.log(content);
};
var receiveOpts = {};
amqpClient.onReceive(messageCallback, receiveOpts).then(function(res) {
  console.log('Start receiving..');
}).catch(function(reason) {
  console.error(reason);
});
```
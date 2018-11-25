The entire architecture can be broken down into 3 components:

* Start a MQTT Broker -- We will use [cloudmqtt](https://www.cloudmqtt.com/) broker [free plan]
* Write an application that publishes messages -- This will be done by Paho MQTT in the mqttMessagingServices class of the framework.
* Write an application that consumes messages -- This will be done by the android app

![](https://drive.google.com/open?id=1jlkcj2M0wKc2apmTfHfLOmKqi5vibGBV)
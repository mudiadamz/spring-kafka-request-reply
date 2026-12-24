# SPRING KAFKA SYNCHRONOUS SEND-REPLY
Ask over Kafka and wait for the answer, with Spring's `ReplyingKafkaTemplate`. The client sends a string, the server reverses it and sends it back on the reply topic: `abcd123` comes back as `321dcba`.

An example from 2021.

## How to run
- Start your docker daemon/service
- cd spring-kafka-request-reply
- Run kafka broker locally
```
docker-compose up -d 
```
- to stop zookeeper and kafka (later)
```
docker-compose rm -fsv
```
- Start spring-kafka-server, which answers the requests
```
cd spring-kafka-server 
mvn spring-boot:run
```
- In a second terminal, run the client's test. It sends a request and checks the reply

```
cd spring-kafka-client 
mvn test
```

## Result Screenshots
- Run spring-kafka-server
  ![alt text](https://github.com/mudiadamz/spring-kafka-request-reply/blob/main/img/spring-kafka-server-run.jpg?raw=true)
- Run test output
  ![alt text](https://github.com/mudiadamz/spring-kafka-request-reply/blob/main/img/request-reply-test-output.jpg?raw=true)
- Kafka tool request topic
  ![alt text](https://github.com/mudiadamz/spring-kafka-request-reply/blob/main/img/kafka-tool-my-topic.jpg?raw=true)
- Kafka tool reply topic
  ![alt text](https://github.com/mudiadamz/spring-kafka-request-reply/blob/main/img/kafka-tool-my-topic-reply.jpg?raw=true)

## Blogs
This is a project example from this blog : [techgalery.com : Spring Kafka - how to use ReplyingKafkaTemplate send and reply synchronously](https://www.techgalery.com/2021/08/spring-kafka-how-to-use.html)

## Who made this

I'm [Adam Mudianto](https://github.com/mudiadamz), a developer lead from Indonesia, making software since 2015. What I lead now, and what went wrong on the way: [three builds](https://mudiadamz.github.io/leading-builds/) (in Indonesian).

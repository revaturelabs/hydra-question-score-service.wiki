# Hydra-question-score-service
This service is responsible for managing the question scores. A question score represents the score and commentary on a given question during a screening. The QuestionScore bean is as follows:

* SimpleQuestion
  * Integer questionScoreId
  * Question question
  * Screening screening
  * Double score
  * String commentary
  * Date beginTime

## Issues
* Swagger has been removed to allow tests to pass since Swagger is interfering with loading ApplicationContext. Suggested solution is to mock the desired Swagger beans using Mockito or a similar mocking framework.

## For further iterations
* Adding working endpoint tests. REST-assured framework is suggested for this. In order for the tests to succeed, the Spring Boot application must be running. While available endpoint tests are functional, they automatically fail in Jenkins because the Spring Boot application is not actually running when Jenkins is running the tests.
* Adding integration testing between services. This requires both services to be running and adequate RabbitMQ configuration.
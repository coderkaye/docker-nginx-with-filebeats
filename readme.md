# Testing Guide

## View Nginx Logs

Follow the nginx logs in real time:
`docker-compose logs nginx -f`

Follow the filebeats logs in real time:
`docker-compose logs filebeat -f`

# Test the application
`curl http://localhost:8080/sample_endpoint`

# Test with force error output
`curl http://localhost:8080/error-test`



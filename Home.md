# Pipeline 

1. Testing Docker image
   - run docker hub
   - build docker image (docker build -t shinyapp .
   - run the docker container (docker run -p 3838:3838 shinyapp)
   - check on http://localhost:3838
  
2. Test if docker image runs on Elastic Beanstalk
   [Tutorial](https://kirtfieldk.medium.com/guid-deploying-container-on-aws-elastic-beanstalk-f586f02c5de5)
   - Create EB instance, creates the ./elasticbeanstalk folder that configures the instance
     eb init -p docker --region eu-central-1 shinyapp
   - 
4. Set up Github Actions 
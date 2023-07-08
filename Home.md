# Pipeline 

1. Testing Docker image + initial image build 
 need to built it once before initialling the Beanstalk application 
   - run docker hub
   - build docker image (docker build -t salzbike .
   - run the docker container (docker run -p 3838:80 salzbike)
   - check on [http://localhost:3838:80](http://localhost:3838:80)
- the built docker image needs to have the same name as in the Dockerfile.aws.json file 
  
2. Test if docker image runs on Elastic Beanstalk
   [Tutorial](https://kirtfieldk.medium.com/guid-deploying-container-on-aws-elastic-beanstalk-f586f02c5de5)
   - Create EB instance, creates the ./elasticbeanstalk folder that configures the instance
    - eb init -p docker -r eu-central-1 salzbike
    - eb create salzbike-env
- encoding needs to be corrected for aws, works fine with docker but problems when pushing to eb with Umlaute 

   - 
4. Set up Github Actions 
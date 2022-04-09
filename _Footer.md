# Project overview:

## Please find [this](http://149.165.152.101:30023/) link for checking out the application.

Project 3 is an extension of the previous phase to include the new dataset MERRA-2 and plot the image for the merra data. 
We selected the attribute 'Temperature of lowest model layer' from the NASA GSFC MERRA dataset. 


Highlights of project phase 3:

1. Extension of an existing project to include additional services which are independent of the existing services.
2. Using a messaging tool RabbitMQ for communication between new services. 
3. Conversion of merra data netCDF4 format to cloud-friendly data format. (We did it in CSV format)
4. Implement CI-CD this includes:
    > Contenarization of each microservice using docker 

    > Use containerization for docker deployment 

    > Able to trigger build and live deployment through Github

    > Deployment of systems in jetstream2   

5. Radar and satellite visualization in UI


Information about the MERRA dataset: 
The dataset has 3 major attributes. 
1. Longitude 
2. Latitude 
3. TLML values (Selected for this project among various other attributes)


System architecture: 

We extended the existing architecture and added two more services namely, MERRA-Data-Ingestor and MERRA-Plotting.
MERRA-Data-Ingestor functionalities:[MERRA data ingestion-Python](https://github.com/airavata-courses/CoDist/tree/dev-merra-data-ingestion)


1. Fetch MERRA data from the server in netCDF4 form.
2. Convert data into a cloud-friendly format (CSV).
3. Upload .csv format file to S3 bucket.
4. Send the name of the file uploaded to S3 and the userId to the MERRA-plotting service using rabbitMQ producer.
5. Send the image url received from Merra-plotting to API gateway.

MERRA-Plotting functionalities: [MERRA data plotting Microservice - Python](https://github.com/airavata-courses/CoDist/tree/dockerChangesMerraPlotting)

1. Receive the name of the CSV file in S3 and userId in the service using rabbitMQ consumer
2. Fetch CSV file from S3 bucket 
3. Plot the graph and upload the plotted image to Cloudinary
4. Send the URL of the image uploaded to Cloudinary to Ingester  

Diagrams for the systems: 

Napkin diagram:

![Blank diagram (7)](https://user-images.githubusercontent.com/94020074/162367803-397837a5-e575-4b81-8105-2fc037c6c3ed.png)


Architecture diagram:

![Blank diagram (6)](https://user-images.githubusercontent.com/94020074/162367820-2b068335-2dba-4b68-addf-787906fa577d.png)

  
Information about each system can be found in the below urls: 


- [Frontend - ReactJS](https://github.com/airavata-courses/CoDist/tree/basic_ui)
- [API Gateway - Java Spring Boot](https://github.com/airavata-courses/CoDist/tree/dev-api-gateway)
- [Plotting Microservice - Python Flask](https://github.com/airavata-courses/CoDist/tree/dev-plotting)
- [History Microservice - Golang](https://github.com/airavata-courses/CoDist/tree/dev-history-service)
- [Registry Microservice - NodeJS](https://github.com/airavata-courses/CoDist/tree/dev-registry)
- [MERRA data plotting Microservice - Python](https://github.com/airavata-courses/CoDist/tree/dockerChangesMerraPlotting)
- [MERRA data ingestion-Python](https://github.com/airavata-courses/CoDist/tree/dev-merra-data-ingestion)


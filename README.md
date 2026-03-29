# Khidma AWS Architecture

Khidma is App to connect Customers with service providers / workers as plumbers, electricians, carpenters, etc. The app is built using AWS services and depends on serverless architecture or high availability, scalability, and pay-as-you-go model for cost efficiency.

khidma app allow cutomers to search for nearby workers, view their profiles, read reviews, and request services. Workers can manage their profiles, accept job requests, and receive notifications for urgent tasks.

## AWS Architecture

![Khidma AWS Architecture](./Images/AWS_SOL.drawio.png)

## AWS Architecture Components

1. Edge Security & Content Delivery

   1. AWS WAF (Web Application Firewall): This is our front gate. It inspects incoming traffic from mobile devices and blocks malicious activity, such as bots, SQL injection, or DDoS attacks, before they ever reach our core application.

   2. Amazon CloudFront (CDN): global Content Delivery Network. It performs two critical tasks here:

      - It routes dynamic API requests securely to our API Gateway.

      - It securely and rapidly delivers static content (like worker profile pictures, service images) directly from S3 to the user's device, caching them at edge locations for faster load times.

2. Authentication & API Routing
   1. Amazon Cognito: our identity provider. It manages the sign-up and login workflows for both Customers and Workers, storing user credentials securely, issuing authentication tokens (JWTs) and allowing multi-factor authentication (MFA) so users can securely access our APIs.

   2. Amazon API Gateway: The central router for our backend. It takes the requests from CloudFront, validates the user's Cognito token, and triggers the correct Lambda microservice based on the specific request (e.g., routing a job request to the "Write job" Lambda).

3. Compute Layer (Serverless Business Logic)
   - we are using AWS Lambda to run our backend code without managing servers. we have divided this into clean, individual microservices this are example maybe more or less depending on the actual features of the app:

   - Save Images: Handles the logic for uploading pictures (ideally by generating an S3 pre-signed URL so the app can upload directly to the bucket).

   - Get Workers: Queries our database to retrieve a list of available service providers (plumbers, tailors, etc.) for the customer.

   - Write Job: Processes a customer's request for a service and saves the new job record into the database.

   - Read Services: Retrieves the catalog of available service types or pulls up the details of an existing job.

   - Get Reviews: Fetches customer reviews for a specific worker or service.

   - Get Ratings: Retrieves the average rating for a worker based on customer feedback.

4. Storage & Database Layer
   1. Amazon S3 (Simple Storage Service): file storage system. It holds all the unstructured media, such as user avatars, shop images, or photos of the problem the customer needs fixed.

   2. Amazon DynamoDB: NoSQL database. It securely stores all of application's structured data: containing multiple tables for our data models such as Users (both customers and workers), Jobs, Services, Reviews, and Ratings. DynamoDB's fast performance and scalability make it ideal for handling the high read/write demands of our app.

5. Asynchronous Event & Notification System
   - This is how we handle the "urgent" job requests without slowing down the customer's app:

   - Amazon EventBridge: Acts as an event bus. When a new urgent job is saved in DynamoDB, it emits an event that EventBridge catches and routes forward.

   - Amazon SNS (Simple Notification Service): Receives the event from EventBridge and acts as a "loudspeaker" to push that message to any subscribed services.

   - Push Notification Lambda: Triggered by SNS, this function runs the specific code required to send a push payload to the mobile devices (likely interfacing with FCM for Android or APNs for iOS) so the worker's phone rings.

6. Observability & Monitoring

   1. Amazon CloudWatch: central logging and metrics hub. used to collect logs from all Lambda functions, monitor API Gateway performance, and set up alarms for any unusual activity or errors.

   2. AWS X-Ray: distributed tracing tool. It helps us visualize the flow of requests through our microservices, identify bottlenecks, and troubleshoot performance issues by showing how long each Lambda function takes to execute and where any errors occur.

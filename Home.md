# Iterable Integration - Iterable API Mock

This application serves as a mock for the Iterable API.

## Overview

The Iterable Integration application serves as a mock for the Iterable API, allowing developers to simulate interactions with the Iterable platform without making actual requests to the Iterable servers. This documentation provides detailed information on setting up, running, and interacting with the application.

## Source Code and Assets

All source code and assets for the Iterable Integration application can be found in the GitHub repository: [Iterable Integration Repository](https://github.com/rah00l/iterable_integration)

## Over-the-Wire Mocks

The Iterable Integration application includes over-the-wire mocks for interactions with the Iterable.com API. These mocks simulate various scenarios such as successful event tracking, invalid parameters, invalid API keys, etc.

## During the implementation of the solution, several trade-offs and decisions were made:

- **Use of Rack Middleware**: The decision to implement a Rack middleware for the fake API server was made to intercept requests from the controllers and generate fake responses. This approach allows for consistent behavior and faster development cycles.

- **Handling of API Responses**: The fake API server mimics the behavior of the real Iterable API closely, providing responses that simulate various scenarios. This ensures that the application behaves as expected under different conditions.

To achieve this, the following endpoints were utilized to mimic the behavior of the real Iterable API:

- **Event Tracking Endpoint**: [https://api.iterable.com/api/events/track](https://api.iterable.com/api/docs#events_track)
  - This endpoint is used to track events within the application. The fake API server responds to requests made to this endpoint, simulating successful event tracking and handling various scenarios such as invalid parameters or unauthorized requests.

- **Email Targeting Endpoint**: [https://api.iterable.com/api/email/target](https://api.iterable.com/api/docs#email_target)
  - This endpoint is utilized for sending email notifications. The fake API server generates responses for requests made to this endpoint, simulating successful email notifications and handling scenarios like failed email delivery.

By leveraging these endpoints and simulating their behavior within the fake API server, the application can effectively interact with the Iterable API without making actual requests to the Iterable servers.

## Setup Instructions

To set up and run the application, follow these steps:

1. Clone the repository to your local machine:

   ```bash
   git clone https://github.com/rah00l/iterable_integration.git
   ```

2. Install dependencies:

   ```bash
   bundle install
   ```

3. Configure the Rails application to use the fake Iterable API:

   Add the following configuration to `config/application.rb`:

   ```ruby
   # Add the middleware to the middleware stack
   config.middleware.use FakeIterableApi
   ```

4. Configure the routes for the fake Iterable API:

   Define routes in `config/routes.rb`:

   ```ruby
   Rails.application.routes.draw do
     # post '/events/track_event', to: 'events#track_event'
     root 'events#index'

     # Route for the create_event action in the EventsController
     post '/events/create_event', to: 'events#create_event'
   end
   ```

5. Run the Rails server:

   ```bash
   rails server
   ```
## Sample CURL Commands

Here are some sample CURL commands to interact with the Iterable API mock:

### Valid - 200

```bash
curl -X POST \
  http://localhost:3000/api/events/track \
  -H 'Content-Type: application/json' \
  -d '{
    "eventName": "Event A",
    "userId": "user123",
    "email": "user@example.com",
    "apiKey": "valid_api_key"
  }'
```

### Invalid Parameters - 400

```bash
curl -X POST \
  http://localhost:3000/api/events/track \
  -H 'Content-Type: application/json' \
  -d '{
    "eventName": "Event A",
    "userId": "123",
    "apiKey": "valid_api_key"
  }'
```

### Invalid API Key - 401

```bash
curl -X POST \
  http://localhost:3000/api/events/track \
  -H 'Content-Type: application/json' \
  -d '{
    "eventName": "Event A",
    "userId": "123",
    "apiKey": "invalid_api_key"
  }'
```

## Additional Documentation

For more detailed documentation on the application functionality and usage, refer to the [YARD documentation](doc/index.html) included in the project.

---

This draft provides an overview of the application, setup instructions, information on over-the-wire mocks, trade-offs and decisions made during implementation, and references to additional documentation. Feel free to refine and expand upon it as needed.

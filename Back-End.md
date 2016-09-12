# Back-End

## Architecture

The back-end application will simply be a RESTful API that the front-end application can connect to.

The API will be built on Node and Express.

## Database

The database will likely be MongoDB, but this is still up for discussion.

See [Database Models](./Database-Models)

If using MongoDB, [Mongoose](http://mongoosejs.com/) is a library that provides quick object modeling for Node.

## Hosting

This application will initially be hosted on the free tier of the Heroku platform. This should make project setup relatively quick.

- [Heroku pricing comparison](https://www.heroku.com/pricing#dyno-comparison)
- [Getting started guide](https://devcenter.heroku.com/articles/getting-started-with-nodejs#introduction)
- [Creating a REST server with MEAN](https://devcenter.heroku.com/articles/mean-apps-restful-api)

Other hosting options considered were:

- [Amazon EC2](https://aws.amazon.com/ec2/)
- [Nitrous](https://www.nitrous.io/pricing/)

Amazon EC2 appeared to be more time-consuming to set up than Heroku.

Nitrous didn't appear to be as flexible as Heroku.
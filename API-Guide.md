1. [Introduction](#introduction)
	1. [What is the Book a Secure Move API?](#what-is-the-book-a-secure-move-api)
	1. [What is this guide?](#what-is-this-guide)
	1. [Who is it for?](#who-is-it-for)
	1. [How should this guide be used?](#how-should-this-guide-be-used)
	1. [Other resources](#other-resources)
	1. [Contact details](#contact-details)
1. Definitions
	1. [Words used in this guide and the API](#words-used-in-this-guide)
	1. [Entity relationship diagram](#entity-relationship-diagram)
	1. [Entity explanation](#entity-explanation)
1. [Architecture of the API](#architecture-of-the-api)
	1. [Diagram](#diagram)
	1. [Security](#security)
	1. [JSON API](#json-api)
	1. [HTTP Return Codes](#http-return-codes)
1. [Uses cases with guidance](#use-cases-with-guidance)
	1. [Receive a Requested Booking and act upon it](#receive-a-requested-booking-and-act-upon-it)
	1. [Search for a Person](#search-for-a-person)
	1. [Create a booking](#create-a-booking)
	1. (Log a journey)
	1. ...
	

# Introduction
This is a guide to using the Book A Secure Move API.

## What is the Book a Secure Move API?
This API is part of the solution built in order to create and manage booking requests to transfer people between locations involved in the justice system. In particular, this API allows suppliers to interact with the booking system, and supports the front-end application (see https://github.com/ministryofjustice/hmpps-book-secure-move-frontend ).

## What is this guide?
This guide is an explanation of how to use the API to accomplish supplier activities

## Who is it for?
This guide is aimed at move suppliers, and in particular the teams responsible for integrating with the Book a Secure Move API

## How should this guide be used?
The first few sections of this guide should be read and understood up to the use cases. The use cases will be added to over time, and so readers may choose to only read the detail of each use case at the point of implementation.

## Other resources
### Swagger spec
> [Swagger](https://swagger.io/docs/specification/2-0/what-is-swagger/) allows you to describe the structure of your APIs so that machines can read them.

The Swagger spec for current version of the Book a Secure Move API can be found at:- https://hmpps-book-secure-move-api-staging.apps.live-1.cloud-platform.service.justice.gov.uk/api-docs/index.html
This spec covers the fine-grained detail of each of the methods and data structures available in the API. Consumers are not necessarily expected to implement all of these. The Swagger spec is instead best used as a reference for those methods and data structures that are required to fulfil a need.

### Source code
The source code for the Book a Secure Move API is publicly available on GitHub at this URL: https://github.com/ministryofjustice/hmpps-book-secure-move-api
Please see the Readme in that repository for more information.

### Internal design documentation
Those working on the API may have access to further design documentation. There is no requirement or desire to make that documentation available elsewhere.

## Contact details
# Definitions
## Words used in this guide and the API
## Entity relationship diagram
## Entity explanation
# Architecture of the API
## Diagram
## Security
## JSON API
## HTTP Return Codes
## Versions
# Uses cases with guidance
## Receive a Requested Booking and act upon it
## Search for a Person
## Create a booking
## (Log a journey)
## ...
	



See also [[Webhooks|Webhook-notifications]]
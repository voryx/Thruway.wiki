# Thruway Documentation

* [Introduction](#introduction)
* [Features](#features)
* [Use Cases](use_cases)
* [Installation](installation)
* [Architecture](architecture)
  * [Client](client) 
  * [Router](router)
* [Modules](modules)
* [Authentication](authentication)
* [Authorization](authorization)
* [Logging](logging)
* [Production](production)


### <a name="introduction"></a>Introduction

Thruway is an open source client and router implementation of [WAMP](wamp.ws) (Web Application Messaging Protocol), for PHP.

WAMP is a lightweight messaging protocol that primarily works over websockets.



### <a name="features"></a>Supported WAMP Features

**Basic Spec** [read more](https://github.com/tavendo/WAMP/blob/master/spec/basic.md)
* [Publish and Subscribe](publish_subscribe)
* Remote Procedure Calls
* Websocket Transport
* Internal Transport\*
* JSON serialization



**Advanced Spec**
* RawSocket Transport
* Authentication
 * WAMP Challenge-Response Authentication
 * Custom Authentication Methods
* [Authorization](authorization)
* Publish & Subscribe
 * Subscriber Black and Whitelisting
 * Publisher Exclusion
 * Publisher Identification
 * Subscriber Meta Events
 * Event History\*
 * Subscription Matching
  * Prefix matching
* Remote Procedure Calls
 * Caller Identification
 * Progressive Call Results
 * Distributed Registrations & Calls\*
 * Caller Exclusion


	_\* Thruway only features_
# Crowd Setup

The Crowd LDAP Server needs to authenticate against an existing application configured in Crowd. 

You can either:
1. [Add an application to Crowd](https://confluence.atlassian.com/display/CROWD/Adding+an+Application); or
2. [Use an existing application](https://confluence.atlassian.com/display/CROWD/Using+the+Application+Browser)

Make sure to remember the application name and the application password for the next step, and to enable the IP Address/Hostname of the node the Crowd RADIUS Server will be running on ([Specify an Application Address](https://confluence.atlassian.com/display/CROWD/Specifying+an+Application%27s+Address+or+Hostname)).

# Crowd RADIUS Server Setup

## Crowd related configuration

The Crowd RADIUS Server needs some configuration to be able to talk to Crowd in the backend. This configuration is stored together with the server configuration in the server's `config.properties`  file (in a standard `crowd.properties` file format):

      #Crowd Server Configuration
     session.lastvalidation=session.lastvalidation
     session.isauthenticated=session.isauthenticated
     application.password=<Crowd application password>
     application.name=<Crowd application name>
     session.validationinterval=0
     crowd.server.url=<Crowd Service Endpoint> 
     session.tokenkey=session.tokenkey
     application.login.url=<Crowd Login URL>

You should fill in:
     `<Crowd application name>`
     `<Crowd application password>`
     `<Crowd Service Endpoint>`
     `<Crowd Login URL>`

## RADIUS Configuration

### Interface and Port

You can configure the interface and the port for the RADIUS Listener:

     server.interface=<Radius Server IP Address>
     server.port=<Radius server port default is 1812>

### Radius Clients

You can configure a set of RADIUS clients with their addresses and corresponding client secrets. This can be done with a comma separated list of entries that contain `address:secret`.

      server.clients=<Radius Client addresses and secrets e.g. 10.0.10.1:3AC6B081-ECAC-4634-9DEF-3D785CCC8BED>

### Security and Scaleability

Additionally you can configure an interval for duplicates and a number of response threads (pool handling the RADIUS requests):
 
      server.duplicate.interval=5000
      server.responsethreads.number=5






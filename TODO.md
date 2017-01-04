TODO
- improve LUA integration
  * init lwm2m from start but hold back registration
  * create lua function to register with server:
    lwm2m.register("host", port, "endpoint-name")

- add function to create hooks into the lwm2m engine and to register
  LUA callbacks - e.g something like:
  lwm2m.addSensor(3303, readValue, "Cel")
  where readValue is a lua call (or maybe a lua variable).

- check what is the cause for the reboots - my current guess is stack.

DONE

- initial implementation of LWM2M in NodeMCU

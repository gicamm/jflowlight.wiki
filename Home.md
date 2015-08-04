# Welcome to the jFlowLight wiki!
jFlowLight is a SDN-controller client that allows provisioning and control of an SDN deployment. This includes support for flows, statistics.
jFlowLight decouples the control from the northbound API provided by the SDN-Controller.
Currently it supports **OpenDaylight** and **Floodlight** (experimentally).

## Latest Release (Stable)
**0.8.2**

## Quick Usage Guide
Below are some examples of the API usage.

### Creating the controller
`final Controller controller = ControllerFactory.builder().
                setControllerType("opendaylight").
                setAddress("192.168.1.55").
                setPort(8181).
                setUser("usr").
                setPwd("strong_pwd").
                build();`




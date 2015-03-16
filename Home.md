# Welcome to the crowd-radius-server wiki!

This package provides a stand-alone server that delegates RADIUS authentication requests to Crowd.
Currently only PAP is supported.

![Fig 1.](https://lh3.googleusercontent.com/-OnqeIZv-RBQ/T_jGdQoB0dI/AAAAAAAAARo/lFIlbamGYkc/s506/crowd-radius-server.png)

The main objective is integration of legacy appliances and network equipment to your Single-Sign-On Environment based on Atlassian Crowd.

## Usage Example

Using the Crowd Radius Server bridge, you can authenticate access to your network infrastructure with the same accounts as used for software services. Atlassian Crowd provides a homogeneous authentication source, no matter how many different internal and external directories are actually configured "behind" it.

An example is the use of RADIUS authentication from WLAN Access Points. Visitors to your office spaces are often already users of a provided software service and may simply use their personal accounts for network access.

![Fig 2.](https://lh6.googleusercontent.com/-Dp5IKWSE3TE/T_lv4fIjXaI/AAAAAAAAASk/j0TvcDC5NwQ/s601/Usage_Example_radius.png)

## Also see
* [Configuration](https://github.com/dwimberger/crowd-radius-server/wiki/Configuration)
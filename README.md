# urinterfaces


[![industrial_ci](https://github.com/UniversalRobots/urinterfaces/actions/workflows/industrial_ci.yml/badge.svg?branch=master)](https://github.com/UniversalRobots/urinterfaces/actions/workflows/industrial_ci.yml)

[![License](https://img.shields.io/badge/License-BSD%203--Clause-blue.svg)](https://opensource.org/licenses/BSD-3-Clause)

## Overview

This repository contains Universal Robots ROS(2) interfaces like messages, services and actions.

In contrast to the
[`ur_msgs`](https://index.ros.org/p/ur_msgs/github-ros-industrial-ur_msgs/#rolling) package, this
package contains the messages as they are published by the robot controller natively starting from
Polyscope 10.7.

The [`ur_robot_driver`](https://github.com/UniversalRobots/Universal_Robots_ROS2_Driver) still uses
the `ur_msgs` package, but it is planned to switch to this package in the future.

## Compatibility with PolyScope X versions

There will be a breaking change from version 9.0.0 to the next one. For example, messages now come in a stamped and a
non-stamped version, and fixed-size arrays became variable-size arrays.
PolyScope X will ship the new messages in version 10.17.0, which is why this package will also have
a breaking change in the next release and this breaking release will come to ROS Jazzy.

| PolyScope X version | Branch to use | Released version          |
|---------------------|---------------|---------------------------|
| up to 10.16.x       | `pre-10.17`   | <= 9.0.0                  |
| 10.17.0 and newer   | `master`      | Build from source for now |

## Build from source

To build this package from source, create a colcon workspace, clone this repository, install all
dependencies and build the workspace.

```bash
cd <your_ws>/src
git clone -b master https://github.com/UniversalRobots/urinterfaces.git
cd <your_ws>
rosdep install --from-paths src --ignore-src -y
colcon build --packages-select urinterfaces
source install/setup.bash
```

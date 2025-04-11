cmake_minimum_required(VERSION 3.0.2)
project(horizon_msgs)

## Compile as C++11, supported in ROS Kinetic and newer
add_compile_options(-std=c++11)

## Find catkin macros and libraries
find_package(catkin REQUIRED COMPONENTS
  std_msgs
  message_generation
)

## Declare the message files to be built
add_message_files(
  FILES
  OperationMode.msg
)

## Generate added messages
generate_messages(
  DEPENDENCIES
  std_msgs
)

## Declare the catkin package
catkin_package(
  CATKIN_DEPENDS message_runtime std_msgs
)

## Specify additional locations of header files
## (For messages, this is usually not needed)
include_directories(
  ${catkin_INCLUDE_DIRS}
)

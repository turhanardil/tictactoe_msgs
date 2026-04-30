cmake_minimum_required(VERSION 3.8)
project(tictactoe_msgs)

find_package(ament_cmake REQUIRED)
find_package(rosidl_default_generators REQUIRED)

rosidl_generate_interfaces(${PROJECT_NAME}
  "msg/BoardState.msg"
  "msg/MoveCommand.msg"
)

ament_package()

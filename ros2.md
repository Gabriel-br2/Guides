# 🤖 ROS 2 Guide — From Basics to Power User

A comprehensive guide to creating, managing, and running ROS 2 workspaces, packages, nodes, topics, services, parameters, launch files, and rosbag. This guide is focused on ROS 2 using Python and C++, with detailed examples and explanations for beginners and intermediate users.

-----

## 📁 Creating a ROS 2 Workspace

A ROS 2 workspace is a directory where you develop and build your ROS packages.

### Steps:

```bash
# Navigate to the desired directory
cd ~/Documents/ros2_projects/

# Create the workspace folder
mkdir ros2_ws_myworkspace
cd ros2_ws_myworkspace/

# Create the src folder (mandatory for ROS)
mkdir src

# Build the workspace (empty for now)
colcon build

# Source the environment
source install/setup.bash
```

> **💡 Tip:** You can automate sourcing with:

```bash
echo "source ~/Documents/ros2_projects/ros2_ws_myworkspace/install/setup.bash" >> ~/.bashrc
```

-----

## 🔄 Every New Terminal Session

When opening a new terminal and working in your workspace, you must always source the environment:

```bash
cd ~/Documents/ros2_projects/ros2_ws_myworkspace/
source install/setup.bash
```

-----

## 🔧 After Editing Code

Always rebuild and source after modifying your code:

```bash
cd ~/Documents/ros2_projects/ros2_ws_myworkspace/
colcon build
source install/setup.bash
```

-----

## 📦 Creating a Package

### Python Package Example:

```bash
cd ~/Documents/ros2_projects/ros2_ws_myworkspace/src/

ros2 pkg create my_py_pkg --build-type ament_python --dependencies rclpy
```

### What Gets Created:

  - `package.xml` → Package metadata and dependencies
  - `setup.py` → Python build instructions
  - `setup.cfg` → Config file
  - Folder `my_py_pkg/my_py_pkg/` → Code files go here
  - Folder `my_py_pkg/test/` → For testing

### Edit `setup.py` to add executables:

```python
entry_points={
    'console_scripts': [
        'my_node = my_py_pkg.my_node:main',
    ],
},
```

-----

## 🧠 Creating Nodes

### Python Node:

```bash
cd ~/Documents/ros2_projects/ros2_ws_myworkspace/src/my_py_pkg/my_py_pkg/
touch my_node.py
chmod +x my_node.py
```

Example structure for a Python node (`my_node.py`):

```python
#!/usr/bin/env python3

import rclpy
from rclpy.node import Node

class MyNode(Node):
    def __init__(self):
        super().__init__('my_node')
        self.get_logger().info('Node has been started!')

def main(args=None):
    rclpy.init(args=args)
    node = MyNode()

    try:
        rclpy.spin(node)
    except KeyboardInterrupt:
        node.get_logger().info('Node stopped cleanly')
    finally:
        rclpy.shutdown()

if __name__ == '__main__':
    main()
```

### Run the Node:

```bash
ros2 run my_py_pkg my_node
```

-----

### C++ Node Example:

  - Create `my_first_node.cpp` inside your package `src/` folder.

Example C++ Node (`my_first_node.cpp`):

```cpp
#include "rclcpp/rclcpp.hpp"

class MyNode : public rclcpp::Node {
public:
    MyNode() : Node("my_cpp_node") {
        RCLCPP_INFO(this->get_logger(), "Node has been started!");
    }
};

int main(int argc, char **argv) {
    rclcpp::init(argc, argv);
    auto node = std::make_shared<MyNode>();
    rclcpp::spin(node);
    rclcpp::shutdown();
    return 0;
}
```

### Update `CMakeLists.txt`:

```cmake
add_executable(cpp_node src/my_first_node.cpp)
ament_target_dependencies(cpp_node rclcpp)

install(TARGETS
  cpp_node
  DESTINATION lib/${PROJECT_NAME}
)
```

### Build and Run:

```bash
cd ~/Documents/ros2_projects/ros2_ws_myworkspace/
colcon build
source install/setup.bash

ros2 run my_cpp_pkg cpp_node
```

-----

## 📡 ROS Topics

### View Topic Messages:

```bash
ros2 interface show example_interfaces/msg/String
```

Example Output:

```plaintext
string data
```

### Manual Topic Subscription:

```bash
ros2 topic echo /topic_name
```

### Manual Topic Publishing:

```bash
ros2 topic pub /topic_name example_interfaces/msg/String "data: 'Hello World!'"
```

-----

### Publisher and Subscriber (PUB/SUB)

#### Publisher (Publisher) in Python

Example structure for a publisher node (`publisher_node.py`):

```python
import rclpy
from rclpy.node import Node
from std_msgs.msg import String

class PublisherNode(Node):
    def __init__(self):
        super().__init__('publisher_node')
        self.publisher_ = self.create_publisher(String, 'topic_name', 10)
        timer_period = 0.5  # seconds
        self.timer = self.create_timer(timer_period, self.timer_callback)
        self.i = 0

    def timer_callback(self):
        msg = String()
        msg.data = f'Hello World: {self.i}'
        self.publisher_.publish(msg)
        self.get_logger().info(f'Publishing: "{msg.data}"')
        self.i += 1

def main(args=None):
    rclpy.init(args=args)
    node = PublisherNode()
    rclpy.spin(node)
    rclpy.shutdown()

if __name__ == '__main__':
    main()
```

#### Subscriber (Subscriber) in Python

Example structure for a subscriber node (`subscriber_node.py`):

```python
import rclpy
from rclpy.node import Node
from std_msgs.msg import String

class SubscriberNode(Node):
    def __init__(self):
        super().__init__('subscriber_node')
        self.subscription = self.create_subscription(
            String,
            'topic_name',
            self.listener_callback,
            10
        )
        self.subscription  # prevent unused variable warning

    def listener_callback(self, msg):
        self.get_logger().info(f'I heard: "{msg.data}"')

def main(args=None):
    rclpy.init(args=args)
    node = SubscriberNode()
    rclpy.spin(node)
    rclpy.shutdown()

if __name__ == '__main__':
    main()
```

-----

## 🔗 ROS Services

### Call a Service Manually:

```bash
ros2 service call /add_two_ints example_interfaces/srv/AddTwoInts "{a: 5, b: 3}"
```

### Create a Service (Server):

The guide provides a Python code example for a service server node.

### Create a Client:

The guide also shows a Python code example for a service client node.

-----

## ⚙️ Parameters

### Run with Parameters:

```bash
ros2 run my_py_pkg parameter --ros-args -p number_pub:=145 -p number_freq:=20.0
```

### Declare and Get Parameters in Python:

```python
self.declare_parameter('number_pub', 102)
self.declare_parameter('number_freq', 5.0)

self.number_pub = self.get_parameter('number_pub').value
self.number_freq = self.get_parameter('number_freq').value
```

-----

## 🚀 Launch Files

### Create a `launch` folder inside the package:

```bash
mkdir launch
```

### Example Launch File (`launch/my_launch.py`):

```python
from launch import LaunchDescription
from launch_ros.actions import Node

def generate_launch_description():
    return LaunchDescription([
        Node(
            package='my_py_pkg',
            executable='parameter',
            name='parameter_node'
        ),
        Node(
            package='my_py_pkg',
            executable='publisher',
            name='publisher_node'
        ),
    ])
```

### Run the Launch File:

```bash
ros2 launch my_py_pkg my_launch.py
```

-----

## 🎥 Rosbag

Record and play back topic data.

### Record all topics:

```bash
ros2 bag record -a
```

### Get information about a bag:

```bash
ros2 bag info {bag_name}
```

### Playback a bag:

```bash
ros2 bag play {bag_name}
```

-----

## 📜 Useful ROS 2 Commands

| Command | Description |
|---------|-------------|
| `ros2 pkg list` | List all packages |
| `ros2 topic list` | List all topics |
| `ros2 service list` | List all services |
| `ros2 node list` | List all active nodes |
| `ros2 interface list` | List all message/service types |
| `ros2 topic hz /topic_name` | Check topic frequency |
| `ros2 topic info /topic_name` | Info about a topic |
| `ros2 param list` | List parameters of a node |
| `ros2 param get /node_name param_name` | Get parameter value |
| `ros2 param set /node_name param_name value` | Set parameter value |

-----

## 🏁 Conclusion

This guide provides a comprehensive overview to get you started with ROS 2 using Python and C++. It covers creating workspaces, building packages, writing nodes, working with topics, services, parameters, launch files, and recording data with rosbag.

> **🔥 Tip:** The ROS 2 ecosystem is vast and powerful. Explore more at [https://docs.ros.org](https://docs.ros.org) for deeper insights.

-----

## 🚀 Happy Robotics\! 🤖

### More information about ROS 2

  * **Middleware:** ROS 2 uses DDS (Data Distribution Service) as its communication middleware. This allows for more reliable and real-time communication between nodes compared to ROS 1's TCP/IP-based architecture. DDS also supports multiple vendors, providing flexibility.
  * **Quality of Service (QoS):** ROS 2 introduces QoS settings, which allow developers to fine-tune the communication between nodes. This is crucial for applications that require specific levels of reliability, latency, or throughput. Examples of QoS settings include `reliability`, `durability`, and `liveliness`.
  * **Nodes and Executables:** A ROS 2 node is an executable program that uses the ROS 2 client library (`rclcpp` for C++ or `rclpy` for Python) to communicate with other nodes. Nodes can be part of a single executable or multiple executables within a package.
  * **Launch Files:** Launch files in ROS 2 are typically written in Python and are more powerful and flexible than the XML-based launch files in ROS 1. They allow for complex logic, command-line arguments, and the ability to compose multiple nodes.
  * **Intra-Process Communication:** ROS 2 supports intra-process communication, which allows nodes within the same process to communicate with each other without going through the DDS middleware. This significantly reduces latency and improves performance.
  * **ament build system:** ROS 2 uses `ament` as its build system, which is a meta-build system based on CMake. It is a successor to ROS 1's `catkin` and is designed to be more modular and flexible, supporting various build types.

  -----

✍ **Author:** Gabiel Rocha de Souza
📅 **Last update:** 2026
🔗 **License:** Free to use and distribute
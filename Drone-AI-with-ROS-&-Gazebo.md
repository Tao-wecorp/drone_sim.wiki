Drone model:

(1) Gazebo: SDF (the shape)
    training still can happen using /gazebo/set_mode_state (on algorithms)

(2) ROS: URDF 
Publish topics; Convert by PySDF; Spawn control
    training will happen actually on /cmd_vel (both on algorithms and controls)
SJTU drone

Control is such a delicate thing. where u put them, how much time you give time to run, a lot of weird behaviours. 


OpenAI:

(1) Env: 
openai_ros
create our own

RL:
(1) Keras-rl
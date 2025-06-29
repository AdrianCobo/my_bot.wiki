# My bot package

Proyecto basado en el canal de youtube de [Articulated Robotics](https://www.youtube.com/@ArticulatedRobotics/videos)

# Objetivo General  
El objetivo de este proyecto es desarrollar y simular un robot diferencial del tamaño de una caja de zapatos, utilizando las capacidades de ROS 2 para la simulación y control de robots. A lo largo de las fases del proyecto, se explorarán diversas tecnologías y conceptos esenciales en robótica.

# Fase 1: Simulación

## Fase 1.1: Uso de Tfs
La primera aproximación elegida fue entender cómo funcionaba el sistema de transformadas en ROS para verificar el comportamiento correcto durante la simulación de nuestro robot a través del paquete tf2.

https://github.com/AdrianCobo/my_bot/assets/98641977/d725b8a4-27a4-4976-9d00-0e46af1a7a92

## Fase 1.2: Diseño de Robot a partir de URDF
Una vez comprendido cómo funcionan los sistemas de transformadas para las articulaciones del robot, se optó por modelar el robot utilizando el formato URDF para que fuera compatible con Gazebo. Para facilitar esta tarea, se decidió también utilizar Xacro, lo que simplificó enormemente el proceso.

## Fase 1.3: Gazebo
Con el archivo URDF listo, se incorporaron los plugins necesarios para que Gazebo pudiera interpretarlo. Además, se tomó la decisión de crear archivos .world y un lanzador para facilitar el inicio de la simulación.

```console
    ros2 launch my_bot launch_real_sim.launch.py
```

Puedes ver el video de demostración aqui: [(Youtube)](https://youtu.be/H0Chc4LrjQw)

[![Alt text](https://img.youtube.com/vi/H0Chc4LrjQw/0.jpg)](https://www.youtube.com/watch?v=H0Chc4LrjQw)

# Fase 2: Simulación de sensores y actuadores

Una vez que se tenía la simulación del chasis, el objetivo pasó a ser la simulación de sensores (cámara, cámara con RGBD y LIDAR), así como el controlador diferencial. Todo esto resultó bastante sencillo de realizar gracias a los plugins ofrecidos por Gazebo para una simulación precisa. Simplemente teníamos que añadir estos plugins utilizando Xacro y generando el URDF que Gazebo utilizaría para la correcta simulación.

Para verificar el correcto funcionamiento, se empleó RViz2 para visualizar los datos captados y el paquete teleop_twist_keyboard para enviar comandos de velocidad al controlador de motores.

Estos archivos se pueden revisar en:
- [Camara](https://github.com/AdrianCobo/my_bot/blob/main/description/camera.xacro)
- [Camara RGBD](https://github.com/AdrianCobo/my_bot/blob/main/description/depth_camera.xacro)
- [Lidar](https://github.com/AdrianCobo/my_bot/blob/main/description/lidar.xacro)
- [Controlador diferencial de Gazebo](https://github.com/AdrianCobo/my_bot/blob/main/description/gazebo_control.xacro)

```console
    ros2 launch my_bot launch_real_sim.launch.py
    ros2 run teleop_twist_keyboard teleop_twist_keyboard
```

Puedes ver un video de demostración aqui: [(Youtube)](https://youtu.be/-zVjHXezQI8)

[![Alt text](https://img.youtube.com/vi/-zVjHXezQI8/0.jpg)](https://www.youtube.com/watch?v=-zVjHXezQI8)

# Fase 3: Control por Joystick y uso de ros2_control.

Aunque el controlador diferencial proporcionado por Gazebo funciona correctamente, dado que se buscaba que el proyecto no solo se quedara en un robot simulado, sino que se llevara a la realidad, se optó por utilizar el paquete estándar de ROS para el control de motores (ros2_control). Esto no solo facilitaría la comunicación con los motores y encoders del robot real, sino que además el controlador resulta considerablemente mejor.

Como en los casos anteriores, simplemente tuvimos que configurar adecuadamente en un archivo .xacro los plugins necesarios para emplear este paquete. El fichero correspondiente se puede revisar [aquí](https://github.com/AdrianCobo/my_bot/blob/main/description/ros2_control.xacro)

Además, dado que el control con teleop_twist_keyboard puede resultar incómodo en algunas ocasiones, también se decidió implementar un control a través de un mando de PlayStation 4. Para lograrlo, se utilizó el paquete ros2 joy, que convierte los valores analógicos del joystick en un mensaje de ROS2 de tipo joy, y el paquete teleop_twist_joy, que convierte los mensajes de tipo joy a tipo cmd, que son los mensajes que comprende el controlador de motores.

*Cabe destacar que el lanzador de la simulación también inicia los nodos del joystick.

# Fase 4: Mapeado y navegación autónoma.

Para esta fase, se optó por utilizar los paquetes más populares de ROS2 para ambos temas. Se empleó el paquete slam_toolbox para la construcción de mapas y el paquete nav2 para la navegación autónoma.

Para lograr un funcionamiento correcto, solo fue necesario instalar los paquetes necesarios y completar los archivos de configuración de ambos paquetes según nuestros requerimientos. Además, slam_toolbox ofrece un panel para RViz2 que simplifica en gran medida el almacenamiento de los mapas generados.

```console
    ros2 launch my_bot launch_real_sim.launch.py
    cd ~/your_ws
    rviz2 -d src/my_bot/robot_view.rviz
    cd ~/your_ws
    ros2 launch nav2_bringup localization_launch.py map:=./src/my_bot/maps/home.yaml use_sim_time:=true
    # publish a 2D point using rviz at your robot map position
    ros2 launch nav2_bringup navigation_launch.py use_sim_time:=true map_subscribe_transient_local:=true
```

Puedes ver un video de demostración aqui: [(Youtube)](https://youtu.be/tctQYJnHBAQ)

[![Alt text](https://img.youtube.com/vi/tctQYJnHBAQ/0.jpg)](https://www.youtube.com/watch?v=tctQYJnHBAQ)

# Fase 5: Planificación

Se consideró una excelente idea pensar en algún uso real para este robot. En ese momento, la práctica propuesta para la asignatura de Planificación y Robótica de Servicios era la de un robot de patrullaje. Por lo tanto, se decidió llevar a cabo este ejercicio utilizando el paquete plansys2, junto con las técnicas de mapeado y navegación autónoma explicadas anteriormente.

Puedes ver un video de demostración aqui: [(Youtube)](https://youtu.be/MbuiRqzs0qQ)

[![Alt text](https://img.youtube.com/vi/MbuiRqzs0qQ/0.jpg)](https://www.youtube.com/watch?v=Q_-EYw8jdps)

# Fase 6: Sensores y actuadores reales

Una vez completadas las pruebas de simulación, se tomó la decisión de adquirir los componentes necesarios para realizar las pruebas en el circuito del robot.

La tarea más desafiante fue establecer la comunicación entre los sensores y actuadores con ROS2, en particular con el controlador de motores y el Arduino. Esto requería la creación de un puente entre ROS2 y Arduino, y se optó por utilizar una solución ya existente, como se puede ver en esta opción. Además, se aprovechó el código proporcionado por Buzzology código de Buzzology para implementar el control diferencial de los motores con Arduino.

Finalmente, para el LIDAR, se adquirió un modelo compatible con ROS2 que ya contaba con sus propios nodos y lanzadores de ROS2.

Puedes ver la lista con todos los componentes y precios [aquí](https://github.com/AdrianCobo/my_bot/blob/readme_updated/Bill.md)

Puedes ver un video de demostración aqui: [(Youtube)](https://youtu.be/Q_-EYw8jdps?si=o-zX6n-kzWKuK6uY)

[![Alt text](https://img.youtube.com/vi/Q_-EYw8jdps/0.jpg)](https://www.youtube.com/watch?v=Q_-EYw8jdps)

Recuerda también que tienes todos los pasos para la correcta puesta a punto y lanzamiento del entorno de simulación, así como los nodos necesarios para ejecutar el código en un robot real parecido.

# Tests:

## My bot Mk2 Joystick control

Puedes ver un video de demostración aqui: [(Youtube)](https://www.youtube.com/shorts/yJ6x7noP0hA)

[![Alt text](https://yt3.googleusercontent.com/KT4Z1J3JNjCKyoHJ9xA7ygYh9z6PdhswTFh7YPeBkGz8lkxBnhvhUrZqDoduH89xp_3Sd2Ord0I=s176-c-k-c0x00ffffff-no-rj)](https://www.youtube.com/shorts/yJ6x7noP0hA)

## My bot Mk2 lidar
<div>
<img width=500px src="https://github.com/AdrianCobo/my_bot/blob/main/imgs/test/lidar_test.jpg" alt="explode"></a>
</div>

## My bot Mk2 camera
<div>
<img width=500px src="https://github.com/AdrianCobo/my_bot/blob/main/imgs/test/camera_test.jpg" alt="explode"></a>
</div>


# Dificultades encontradas:
- Actualización de paquetes de Ros.
- Descubrimiento de nodos de Ros en diferentes maquinas por wifi ([analisis](https://github.com/AdrianCobo/my_bot/blob/main/analisis_wifi_ros2.pdf)).
- Impresión 3D.
- Paralelo de las ruedas.
- Precisión y exactitud de los encoders.

# Referencias
- [Canal de Josh Newans](https://www.youtube.com/@ArticulatedRobotics)
- [Gazebo](https://gazebosim.org/home)
- [Xacro](https://wiki.ros.org/xacro)
- [Urdf](https://wiki.ros.org/urdf)
- [Tf](https://wiki.ros.org/tf)
- [Teleop_twist_keyboard](https://wiki.ros.org/teleop_twist_keyboard)
- [teleop_twist_joy](https://wiki.ros.org/teleop_twist_joy)
- [Lidar](https://www.slamtec.com/en/lidar/a1)
- [Joy](https://wiki.ros.org/joy)
- [Slam_toolbox](https://wiki.ros.org/slam_toolbox)
- [Nav2](https://navigation.ros.org/)
- [Plansys2](https://plansys2.github.io/)

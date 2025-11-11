# Spider_Robot_HCR
# 🤖 Final Robot + EstructuraFinal Structure for Gazebo & RViz

This project contains the full simulation setup for:
- A **custom URDF robot** (`final_robot_combine_complete.urdf`)
- A **static environment structure** (`EstructuraFinal.STL`) imported into **Gazebo**

It allows visualizing the robot in **RViz** and simulating it with environment context in **Gazebo**.

---

## 📁 Project Structure

```
catkin_ws/
└── src/
    └── final_robot_combine_complete/
        ├── launch/
        │   ├── display.launch      # RViz visualization
        │   └── gazebo.launch       # Gazebo simulation
        ├── urdf/
        │   └── final_robot_combine_complete.urdf
        ├── meshes/
        │   └── *.STL               # Robot mesh files
        ├── CMakeLists.txt
        └── package.xml
```

### 🏗️ Gazebo Structure: EstructuraFinal

```
~/.gazebo/models/EstructuraFinal/
├── model.config               # Gazebo metadata
├── model.sdf                  # Description of object in SDF format
└── meshes/
    └── EstructuraFinal.STL    # STL mesh of the environment
```

---

## ✅ Prerequisites

Ensure the following are installed:

- ROS Noetic (`ros-noetic-desktop-full`)
- Gazebo 11 (bundled with ROS Noetic)
- RViz
- SolidWorks (for exporting STL)
- `catkin_tools` (optional but recommended)

---

## 🧭 Instructions

### 🔧 1. Build the Workspace

```bash
cd ~/catkin_ws
catkin_make
source devel/setup.bash
```

---

### 📌 2. Launch RViz with URDF Robot

```bash
roslaunch urdf_tutorial display.launch model:=/root/catkin_ws/src/final_robot_combine_complete/urdf/final_robot_combine_complete.urdf
```
<img width="661" height="489" alt="image" src="https://github.com/user-attachments/assets/325ebe73-c844-46ab-ac5e-a46170885316" />

If you're not using `urdf_tutorial`, update the launch file accordingly (e.g., use `display.launch` inside your own package).

---

### 🌍 3. Add Structure to Gazebo

**Create Gazebo model folder**:

```bash
mkdir -p ~/.gazebo/models/EstructuraFinal/meshes
cp /root/EstructuraFinal.STL ~/.gazebo/models/EstructuraFinal/meshes/
```

**Add `model.config` and `model.sdf`** to `~/.gazebo/models/EstructuraFinal/`.

You can rename the `.sdf.xml` file (from SolidWorks or other tools) like this:

```bash
mv model.sdf.xml model.sdf
```

Now Gazebo will detect it properly.

---

### 🚀 4. Launch Gazebo Simulation

```bash
cd ~/catkin_ws
catkin_make
source devel/setup.bash

roslaunch final_robot_combine_complete gazebo.launch
```
<img width="975" height="506" alt="image" src="https://github.com/user-attachments/assets/22f6b0e9-c302-4989-8215-08879a3bfea2" />
<img width="975" height="534" alt="image" src="https://github.com/user-attachments/assets/134c34c9-53ec-4347-b7d9-0ebdff0084b2" />

---

## 🧩 Troubleshooting

- ✅ Make sure `.urdf` and `.stl` files are accessible and permissions are correctly set.
- 🧼 If a link (e.g., `Foot_Link5`) is missing in Gazebo:
  - Check if it's defined in URDF.
  - Ensure correct spelling and mesh reference.
- 🧱 If Gazebo doesn't load the STL, check:
  - Orientation and size in STL (use meters).
  - File naming and extension casing.

---

## 📚 License

This project is for academic and educational purposes. All mesh files are property of the designer. Please cite if reused.

---

## ✍️ Author

Andres Albert – [@andreseaf](https://github.com/andreseaf)

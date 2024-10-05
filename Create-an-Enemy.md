**Guide to Creating a Custom Enemy in the Godot Project**

Creating a custom enemy in this Godot project is a straightforward process, thanks to the modularity and reusable components provided in the codebase. Follow these steps to implement a new enemy type based on existing logic and scripts.

### Prerequisites

- **Godot**: Make sure to download the .NET version of Godot.

### Getting Started

1. **Clone the Repository**
   
   Clone this repository to your local machine.

2. **Download Godot**

   Go to the Godot Downloads page and download the latest version of the .NET Godot engine for your operating system.

3. **Extract Godot**

   Extract the downloaded Godot ZIP file to your desired directory.

4. **Launch Godot**

   Open the Godot executable from the folder where you extracted it.

5. **Import the Project**

   In the Godot project manager, click the Import button, then navigate to the folder where you cloned the repository.

6. **Select the Project**

   Once you’ve selected the project folder, click Import & Edit to load the project in Godot.

### Step 1: Create a New Scene for the Enemy

1. **Duplicate an Existing Scene**:

   - Navigate to `objects/enemies/` in the project folder and choose an existing enemy, like `Gremlin/Gremlin.tscn`.
   - Duplicate the scene and rename it to match your new enemy type, e.g., `objects/enemies/MyEnemy/MyEnemy.tscn`.

2. **Edit the Scene**:

   - Open the duplicated scene in the Godot editor.
   - Update the nodes as needed:
     - **Node Structure**: Keep the basic structure, including `RigidBody2D` for physics, `CollisionShape2D` for collision, `Sprite2D` for visuals, and `NavigationAgent2D` for pathfinding.
     - **Sprite Update**: Replace the `Sprite2D` texture (`enemy.png`) with a new image for your custom enemy. You can add a new sprite to the `assets/` folder and link it in the `Sprite2D` node.
     - **Collision Adjustments**: Modify the collision shape if your new enemy has a different size or form.

### Step 2: Create the Custom Script

1. **Duplicate and Edit Script**:

   - Copy an existing enemy script, such as `GremlinController.gd` or `GromlinController.gd`, and rename it, e.g., `MyEnemyController.gd`.
   - Place the script inside the same directory as your new enemy scene, e.g., `objects/enemies/MyEnemy/`, and attach the script to the enemy scene in the Godot editor.

2. **Edit the Script**:

   - Update the **class\_name** to match your enemy type, e.g., `class_name MyEnemyController`.
   - Update the **enemy-specific properties** to define your custom enemy's behavior:
     - **Run Speed, Roam Speed, Turn Speed**: These determine how the enemy moves in different states.
     - **Health, Damage**: Adjust `health` and `player_damage` to fit your enemy’s difficulty level.
     - **Abilities**: Set other variables like `can_melee` or `shoots_projectile` based on whether your enemy attacks with melee or projectiles.

### Step 3: Update Enemy Behavior

1. **States and Navigation**:

   - The base `Enemy.gd` script handles the majority of the enemy behavior, including states (`UNALERT` and `ALERT`) and roaming.
   - If you need custom behavior, you can extend functions like `handle_roaming()` or `handle_attacking()` to add new logic or interactions. For example, you could implement a unique attack pattern, add special abilities, or create new roaming behaviors specific to your custom enemy.

2. **Custom Attacks**:

   - If your enemy uses projectiles, ensure you create a new projectile scene by duplicating `GromlinProjectile.tscn`.

### Step 4: Add the Enemy Using the ToolGun

1. **Add the Enemy to the ToolGun**:

   - Open the `ToolGun` script and locate the enemies array.
   - Add the name of your new enemy (`MyEnemy`) to the enemies array. The ToolGun will automatically resolve the scene path and allow you to instance it using the ToolGun in the game.

### Step 5: Test and Iterate

1. **Run the Scene**:

   - Play the map scene to see how your new enemy behaves.
   - Make sure it properly transitions between states, attacks as expected, and interacts correctly with the player.

2. **Adjust Parameters**:

   - Modify any parameters in `MyEnemyController.gd` for balancing. You may need to adjust health, speed, or attack properties based on the difficulty level you want.

3. **Debugging**:

   - Use Godot's debugger and `print()` statements to identify any issues with movement, collisions, or behavior logic.

### Summary

By following these steps, you can create a custom enemy in your Godot project. You leveraged the existing enemy scripts and structures, which makes this process efficient and ensures your custom enemy integrates well into the existing codebase. With this guide, you should be able to create unique enemies that enhance the gameplay experience and add more depth to your project.
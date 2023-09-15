# ECS System

## Overview

Entity Component System (ECS) is a paradigm for how to manage objects within a game world. There are many articles on the benfits of using them, which I won't tread over, but the general benefit to using them is they tend to be faster due to cache efficiency than more traditional object orientated designs.

## Source Code

The source code for the core ecs sytem is stored in workshop.engine/ecs

## Objects

Objects are the core of the ECS system. In workshop they exist as purely a 64bit handle, they are not classes and contain no data or logic. They are simple a handle that you can attach components to. 

Objects are modified and queried through the object_manager class (which is owned by a world).

You can create and destroy objects by calling these functions of the object_manager
```cpp
object create_object(const char* name);
void destroy_object(object obj);
```

## Components

Components are blocks of data that can be added to an object, they can be anything from a world transform to camera properties. Components contain no logic, and exist purely as a flat data struct.

You can add or remove components from an object by calling these functions of the object_manager:
```cpp
template <typname component_type>
component_type* add_component(object handle);

template <typname component_type>
void remove_component(object handle);
```

## Component Filters

Component filters are used to efficiently iterate over all objects in a world that have a set of components. 

They expose a simple interface similar to an std::vector.

Say you wanted to iterate over all objects that contain a camera_component and a transform_component, you could do something like this:

```cpp
component_filter<camera_component, const transform_component> filter(m_object_manager);
for (size_t i = 0; i < filter.size(); i++)
{
    object handle = filter.get_object(i);
    const transform_component* transform = filter.get_component<transform_component>(i);
    camera_component* camera = filter.get_component<camera_component>(i);

    // Do something
}
```

You can also exclude objects that have a specific component by using the "excludes" modifier, like so:

```cpp
component_filter<excludes<camera_component>, const transform_component> filter(m_object_manager);
```

## Systems

Systems are what tie all of the ECS system together, they are ticked every frame and are responsible for perform some type of logic on relevant objects. For example if you had a rotating_object component, you could have a rotation_object_system which would take every object with that component type and rotate in in the game.

## Parallel Updates

An extremely important thing to know about systems is that for performance, they are all run concurrently, so care must be taken with multiple systems reading/writing the same data at the same time. In general this is not an issue as systems tend to have fairly explicit ownership over the components they are modifying. If there are dependencies though, systems can define predecessor/successor systems which must run before/after them. This is done in the constructor by calling one of these functions:

```cpp
template <typename system_type>
void add_predecessor();
template <typename system_type>
void add_successor();
```

## Modifying components

When game code wants to make modifications to a component (say change the world location of a transform_component) they do so by calling public commands in the system responsible for it, rather than modifying the component directly. This allows us to avoid dependency issues with modifying components as the world is updating, as well as allows us to lazily update components as they change, rather than having to keep shadow state to know when component values have changed. 

For example the transform_system has an api that provides functions such as:

set_parent
set_world_transform
set_local_transform

## Registering systems

The object_manager only updates systems that have been registered to it. Registration is performed by a callback set in engine::set_system_registration_callback, this callback is expected to be set in the game app and define any systems the game will use. This callback is invoked on every object_manager thats created.

All the core "game framework" systems are registered in default_systems.cpp.

## Reflection

To allow modifiying components in the editor and easy serialization, a simple reflection system is supported. This is expected to be supported by all components. Failure to support it will result in incorrect serialization and inability to modify it in the editor.

This is a simple example of what you would put at the end of a "camera_component" class if you wanted to expose an fov field.

```
BEGIN_REFLECT(camera_component, "Camera", component, reflect_class_flags::none)
    REFLECT_FIELD(fov, "Field Of View", "Field of view of the camera in degrees.")
END_REFLECT()
```

For more information on all the reflection commands available please see reflect.h

## Example

Say we want to create a new component that makes an object rotate at a given speed each frame.

```cpp
class rotate_component : public component
{
public:
    float speed = 10.0f;

public:

    BEGIN_REFLECT(rotate_component, "Rotate", component, reflect_class_flags::none)
        REFLECT_FIELD(speed, "Speed", "Speed of rotation in radians per second.")
    END_REFLECT()
};

class rotate_system : public system
{
public:
    rotate_system::rotate_system(object_manager& manager)
        : system(manager, "Rotate system")
    {
        // We want to modify the transform befor the transform_system runs so when
        // it runs it has the rotated transform.
        add_successor<transform_system>();
    }

   virtual void step(const frame_time& time) override
   {    
        transform_system& transform_sys = m_manager.get_system<transform_system>();
        
        component_filter<rotate_component, const transform_component> filter(m_manager);        
        for (size_t i = 0; i < filter.size(); i++)
        {
            object handle = filter.get_object(i);
            const transform_component* transform = filter.get_component<transform_component>(i);
            rotate_component* comp = filter.get_component<rotate_component>(i);
            
            transform_sys.set_local_rotation(
                handle, 
                transform->local_location,
                transform->local_rotation * quat::angle_axis(comp->speed * time.delta_seconds, vector3::up),
                transform->local_scale
            );
        }
   }
};

void some_function(object_manager& obj_manager)
{
    object handle = obj_manager.create_object("Rotating Object");
    obj_manager.add_component<rotate_component>(handle);
};
```
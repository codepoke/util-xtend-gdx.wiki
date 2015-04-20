Mappers is an ActiveAnnotation which can be used with the Artemis framework to generate the **ComponentMappers** for given targets, and create extension methods which allow components to be accessed in a variable-access like syntax.

```xtend
// Given an Entity entity, and a Component type HealthComponent; this allows syntax such as:
val health = entity.health

// As opposed to:
val health = ComponentMapper.get(entity) // or
val health = entity.getComponent(HealthComponent.class)
```

This allows syntax such as: **_entity.health_** to access the **_HealthComponent_**, as opposed to using a **_ComponentMapper.get(entity)_**, or **_entity.getComponent(HealthComponent.class)_**

The Active Annotation performs the following operations on the targeted class:

* It adds **@Wire(injectInherited=true)** to the class
* It adds **ComponentMapper** fields which target the given components. Each field's name is constructed by decapitalizing, stripping the restricted strings and prepending "$". E.g.: "HealthComponent" becomes "$health"
* It adds a private method to the target class which accepts an Entity and delegates to the **ComponentMapper** field's get(). The name of this method is similar to the field name, without the prepended "$". E.g.: "HealthComponent" becomes "health(Entity e)"

Finally, the annotations adds a warning to the class if the annotation is used on something other than an **EntitySystem**, **Layer**, or **EntityWidget**.

Per example:


```xtend
@Mappers(HealthComponent)
class HealthSystem extends EntitySystem {
   
}
```
expands into:

```xtend
@Mappers(HealthComponent)
@Wire(injectInherited = true)
class HealthSystem extends EntitySystem {
   
    ComponentMapper<HealthComponent> $health

    def health(Entity e){
       $health.get(e)
    }

}
```

## Layers

Objects are rendered in order of their layer from lowest to highest value. Objects within the same layer are then drawn based on their position in entity hierarchy of your world - parents being drawn before their children. This means that layers are usually not necessary in most situations, since the entity hierarchy already determines render order in a natural way.

> Note: The built-in UI elements provided by the engine have a default layer value of `100.0`.

The `layer` property of can be any real number value, including negative numbers! A good way to manage layers for you project is to create an `enum` which contains the names of your layers and their corresponding values.

E.g:
```
enum MyLayer(val value: Float):
  case Background extends MyLayer(0)
  case Foreground extends MyLayer(10)
  case UI extends MyLayer(100)
  case UI_Overlay extends MyLayer(100.1)

// Get the name and value of the 'Background' layer
val name: String = MyLayer.Background.toString
val value: Float = MyLayer.Background.value

println(s"Name: $name, Value: $value")

// OUTPUT:
// Name: Background, Value: 0.0
```
This way, you can always change the values or name of your layers in one place.

> Note: For performance reasons its ideal to group objects into the same layers instead of having all their layers values be unique. This is because the renderer has to render them in order, based on their layers and place in the entity hierarchy; Meaning the renderer could render more objects at the same time if they share the same layer. <--- THIS SEEMS INCORRECT
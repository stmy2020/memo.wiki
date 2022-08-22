# singleton

Type of object (instance) that can be only instantiated once.

Example:

```
class Singleton {
    private static Singleton single_instance = null;
  
    public String s;
  
    private Singleton() {
        s = "Hello I am a string part of Singleton class";
    }
  
    public static Singleton getInstance() {
        if (single_instance == null)
            single_instance = new Singleton();
  
        return single_instance;
    }
}
```

# prototype

Copying from an another existing object rather than creating a new instance.
When object creation is time consuming, and costly operation, so we create objects with the existing object itself.

Example:

```
abstract class Color implements Cloneable
{
     
    protected String colorName;
      
    abstract void addColor();
      
    public Object clone()
    {
        Object clone = null;
        try
        {
            clone = super.clone();
        }
        catch (CloneNotSupportedException e)
        {
            e.printStackTrace();
        }
        return clone;
    }
}
 
class blueColor extends Color
{
    public blueColor()
    {
        this.colorName = "blue";
    }
  
    @Override
    void addColor()
    {
        System.out.println("Blue color added");
    }
     
}
 
class blackColor extends Color{
  
    public blackColor()
    {
        this.colorName = "black";
    }
  
    @Override
    void addColor()
    {
        System.out.println("Black color added");
    }
}
  
class ColorStore {
  
    private static Map<String, Color> colorMap = new HashMap<String, Color>();
      
    static
    {
        colorMap.put("blue", new blueColor());
        colorMap.put("black", new blackColor());
    }
      
    public static Color getColor(String colorName)
    {
        return (Color) colorMap.get(colorName).clone();
    }
}
 
 
// Driver class
class Prototype
{
    public static void main (String[] args)
    {
        ColorStore.getColor("blue").addColor();
        ColorStore.getColor("black").addColor();
        ColorStore.getColor("black").addColor();
        ColorStore.getColor("blue").addColor();
    }
}
```
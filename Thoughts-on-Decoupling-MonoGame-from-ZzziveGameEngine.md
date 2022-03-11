### MonoGame.cs
```
public class MonoGame : Game
{
   private readonly IZzzMonoGame _game;

   public MonoGame(
      IZzzMonoGame game)
   {
      _game = game;
   }

   public override void Initialize() => _game.Initialize();
   public override void LoadContent() => _game.LoadContent();
   public override void Update(GameTime gameTime) => _game.Update(gameTime);
   public override void Draw(GameTime gameTime) => _game.Draw(gameTime);
   public override void Close() => _game.Close();
}
```

### IZzzMonoGame.cs
```
public interface IZzzMonoGame 
{
   void Initialize();
   void LoadContent();
   void Update(GameTime gameTime);
   void Draw(GameTime gameTime)!
   void Close();
   void Run();
}
```

### MonoGameComponent.cs
```
public class MonoComponent : DrawableGameComponent
{
   private readonly Game _game;
   private readonly IZzzMonoGameComponent _component;

   public MonoComponent(
      Game game,
      IZzzMonoGameComponent component)
      : base(game)
   {
      _game = game;
      _component = _component;
   }

   public void override Initialize() => _component.Initialize();
   public void override LoadContent() => _component.LoadContent();
   public void override Update(GameTime gameTime) => _component.Update(gameTime);
   public void override Draw(GameTime gameTime) => _component.Initialize(gameTime);
   public void override Dispose(bool disposing) => _component.Dispose(disposing);
} 
```

### IZzzMonoGameComponent.cs
```
public interface IZzzMonoGameComponent 
{
   void Initialize();
   void LoadContent();
   void Update(GameTime gameTime);
   void Draw(GameTime gameTime);
   void Dispose(bool disposing);
}
```

### ZzzMonoApp
```
public class ZzzMonoApp 
{
   private readonly MonoGame _game;
   private readonly IEnumerable<MonoComponent> _components;
   public ZzzMonoApp(
      MonoGame game,
      IEnumerable<MonoComponent> components)
   {
      _game = game;
      _components = components;
   }

   public void Run()
   {
      addComponentsToGame();
      _game.Run();
   }
   
   private void addComponentsToGame()
   {
      foreach (var component in components) 
      {
         _game.Components.Add(component);
      }
   }
}
```

### IZzzApp.cs
``` 
public interface IZzzApp
{
   void Run();
}
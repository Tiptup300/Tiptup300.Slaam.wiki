```
public interface IZzzMonoGame 
{
   void Initialize();
   void LoadContent();
   void Update(TimeSpan timeSpan);
   void Draw(TimeSpan timeSpan)!
   void Close();
}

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
   public override void Update(TimeSpan timeSpan) => _game.Update(timeSpan);
   public override void Draw(TimeSpan timeSpan) => _game.Draw(timeSpan);
   public override void Close() => _game.Close();
}

public class ZzzMonoApp 
{
   public ZzzMonoApp(
      MonoGame game,
}
```
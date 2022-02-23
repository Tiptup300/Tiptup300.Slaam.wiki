``` 
public class LogoScreenLogic : IStateLogic<GameStartedState>, IStateLogic<LogoScreenState>
{
   public IState Update(GameStartedState state) => return new LogoScreenState();

   public IState Update(LogoScreenState state) 
   {
      switch (_state.StateIndex)
      {
          case 0:
              initFadeInState();
              break;
          case 1:
              fadeInState();
              break;
          case 2:
              holdState();
              break;
          case 3:
              fadeOutState();
              break;
      }
   }
}
```

```
public class CharacterSelectScreen : IStateLogic<CharacterSelectStartState>, IStateLogic<CharacterSelectScreenState>
{
   public IState Update(CharacterSelectStartState state) => new CharacterSelectScreenState(gameType: state.GameType);

   public IState Update(CharacterSelectScreenState state) 
   {
      List<CharacterShell> selectedCharacters;

      // do logic that creates a set of characters
      return new CharactersSelectedState(
         selectedCharacters: selectedCharacters,
         gameType: state.GameType);
   }
}
```

```
public class CharactersSelectedStateLogic : IStateLogic<CharactersSelectedState> 
{
   public IState Update(CharactersSelectedState state)
   {
      switch(state.GameType) 
      {
         case GameType.Survival:
            return new SurvivalGameTransisitionState(selectedCharacters: state.SelectedCharacters);
         default:
            return new LobbyScreenState(gameType: state.GameType, selectedCharacters: state.SelectedCharacters);
      }
   }
}
```

```
public class LobbyScreenLogic : IStateLogic<LobbyScreenState> 
{ 
   public IState Update(LobbyScreenState state)
   {
      // do logic that creates bots and adds them to the selectedCharacters
      return new GameStartState(
   }
}
```
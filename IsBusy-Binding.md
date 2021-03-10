#### Vorausgesetzte Lektüre

- [Bindings](https://github.com/toligmueller/WPF-MVVM-App-.NET5.0/wiki/Bindings)
- [Commands](https://github.com/toligmueller/WPF-MVVM-App-.NET5.0/wiki/Commands)

# 

An dieser **Binding Property** ist im eigentlichen Sinne nichts besonders.
Sie dient dem zweck sowohl im **ViewModel** als auch in der **View** einen Check zu haben ob gerade ein Prozess am laufen ist.

```c#
public bool IsBusy
{
    get => _isBusy;
    set
    {
        if (SetProperty(ref _isBusy, value))
        {
            // Update aller Commands des ViewModels mit
            // OnPropertyChanged(nameof(x) triggern.
        }
    }
}
```

Im **RelayCommand** würde dessen Implementation wie folgt aussehen:

```c#
public RelayCommand BeispielCmd => new(
    () =>
    {
        IsBusy = true;
        try 
        {
            // Was auch immer euer Herz begehrt...
        }
        catch (Exception ex)
        {
            // Fehler behandlung...
        }
        finally
        {
	        IsBusy = false;
        }
    },
    () => !IsBusy
);
```

Dies führt dazu das der **RelayCommand** nur ausführbar ist wenn kein Prozess im Gange ist und selbst wenn es zu einem Fehler kommt, der nicht zum Absturz führt, **IsBusy** wieder zurückgesetzt wird. 

Im **View** könnte man einen Lade-Kreis Element dran binden.
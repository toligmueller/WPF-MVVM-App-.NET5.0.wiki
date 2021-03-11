Der Messenger dient dazu zwischen **ViewModels** und zwischen **Models** zu kommunizieren.

*Hier verwenden wir ausschließlich den **WeakReferenceMessenger***.

Wie beim Radio, werden Nachrichten ins *Limbo* gesendet, on einer zuhört ist nicht garantiert, gleich ist auch einem Zuhörer nicht garantiert das jemand sendet. 

## Channel

Jede Kommunikation findet über so genannte **Channels** statt, diese definieren den Typ der Nachricht.

```c#
using Microsoft.Toolkit.Mvvm.Messaging.Messages;

namespace Beispiel.Channels
{
    public class BeispielChannel : ValueChangedMessage<int>
    {
        public BeispielChannel(int msg) : base(msg) { }
    }

    public class BeispielChannelRequest : RequestMessage<int> { }
}
```

## Senden

```c#
using Microsoft.Toolkit.Mvvm.Messaging.Messages;
```

```c#
WeakReferenceMessenger.Default.Send(new Channels.BeispielChannel(1));
```

## Empfänger

Damit eine Nachricht empfangen werden kann muss die *Klasse* zum einen geladen sein und die von *ObservableRecipient* vererbte Eigenschaft **IsActive** auf *true* gesetzt werden. Hier durch Konstruktor und Destruktor gesetzt, kann man dies auch alternativ von anderen stellen aus regeln.

```c#
using Microsoft.Toolkit.Mvvm.Messaging.Messages;

public class BeispielPageViewModel : ObservableRecipient
{
    public BeispielPageViewModel() 
    {
        IsActive = true;
    }
    ~BeispielPageViewModel() 
    {
        IsActive = false;
    }
    
    protected override void OnActivated()
    {
        // Empfänger
        WeakReferenceMessenger.Default.Register<Channels.BeispielChannel>(this, (r, m) => 
        {
            // m.Value enthält die Nachricht
        });
        base.OnActivated();
    }
}
```

## Anfragen

```c#
using Microsoft.Toolkit.Mvvm.Messaging.Messages;
```

```c#
int Wert = WeakReferenceMessenger.Default.Send(new Channels.BeispielChannelRequest());
```

## Einflussbereiche

Ob eine Nachricht empfangen wird, oder an welche Hörer sie gesendet wird hängt vom Einflussbereich ab.

#### Channel

Kommunikation findet nur unter **Sender** und **Empfänger** im selben **Channel** statt, dies ist der kleinste **Einflussbereich**.

#### Token

Diese werden mit den **Channels** mit gesendet, nur **Sender** und **Empfänger** mit dem selben **Channel** und **Token** können Kommunizieren.

#### Messenger

**Microsoft.Toolkit.Mvvm** liefert einen Default Messenger, es ist aber möglich einen eigenen zu schaffen.
*Coming soon...*

Dieser bieten den größten **Einflussbereich** und ist auch das Ende, über den **Messenger** hinaus, z.B. zu anderen **Messenger** ist keine Kommunikation möglich.
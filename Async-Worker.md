#### Vorausgesetzte Lektüre

- [IsBusy](https://github.com/toligmueller/WPF-MVVM-App-.NET5.0/wiki/IsBusy-Binding)
- [Commands](https://github.com/toligmueller/WPF-MVVM-App-.NET5.0/wiki/Commands)

# 

### Abhängigkeiten

```c#
using System.ComponentModel;
using Microsoft.Toolkit.Mvvm.Input.Wpf;
```

### Implementation

```c#
private BackgroundWorker worker { get; set; }

public bool IsBusy
{
    get => _isBusy;
    set => SetProperty(ref _isBusy, value);
}
private bool _isBusy = false;

private void ProgressChanged(object sender, ProgressChangedEventArgs e)
{
    if (e.UserState != null)
    {
	// Wenn "ReportProgress" eine Payload mitgesendet wurde, kann diese hier verarbeitet werden.
    }
    if (e.ProgressPercentage != 100)
    {
        // Wenn Aufgabe beendet wurde.
        IsBusy = true;
    }
}

void ProcessCompleted(object sender, RunWorkerCompletedEventArgs e)
{
    IsBusy = false;
}
```

### Ausführen

```c#
public RelayCommand BeispielCmd => new RelayCommand(
    () =>
    {
        worker = new BackgroundWorker { WorkerReportsProgress = true };
        worker.DoWork += BeispielFunction;
        worker.ProgressChanged += new ProgressChangedEventHandler(ProgressChanged);
        worker.RunWorkerCompleted += new RunWorkerCompletedEventHandler(ProcessCompleted);
        worker.RunWorkerAsync();
    },
    () => !IsBusy
);
```

### Aufgabe

```c#
private void BeispielFunction(object sender, DoWorkEventArgs e)
{
    worker.ReportProgress(1);
    // Teilaufgabe
    worker.ReportProgress(33, "Teilaufgabe erledigt...");
    // Teilaufgabe
    var payload = new BeispielTeilErgebniss() { Status = "OK"};
    worker.ReportProgress(66, payload);
    // Teilaufgabe
    worker.ReportProgress(100);
}
```


### Model
```c#
using Microsoft.Toolkit.Mvvm.ComponentModel;
using System.ComponentModel;

namespace Beispiel.Models
{
    public class BeispielModel : ObservableObject, IDataErrorInfo
    {
        public string Inhalt 
        {
            get => _inhalt;
            set => SetProperty(ref _inhalt, value);
        }
        private string _inhalt;
        
        public string Error => null;

        public string this[string columnName]
        {
            get
            {
                switch (columnName)
                { 
                    case nameof(Inhalt):
                        if (string.IsEmptyOrNull(Inhalt))
                        {
                            return "Inhalt darf nicht leer sein";    
                        }
                        break;
                }

                return string.Empty;
            }
        }
    }
}
```

### Viewmodel
```c#
using Microsoft.Toolkit.Mvvm.ComponentModel;
using Beispiel.Models;

namespace Beispiel.ViewModels
{
    public class BeispielViewModel : ObservableObject
    {
        public BeispielModel Beispiel {get; set;} = new BeispielModel();
        {
            get => _inhalt;
            set => SetProperty(ref _inhalt, value);
        }
    }
}
```

### View
```XAML
<Window x:Class="Beispiel.Views.MainWindowView"
	xmlns="http://schemas.microsoft.com/winfx/2006/xaml/presentation"
    	xmlns:x="http://schemas.microsoft.com/winfx/2006/xaml"
	Title="MainViewWindow" 
        Height="300" 
        Width="300">
    <Grid>
        <TextBox Text={Binding Inhalt, ValidatesOnDataErrors="True"}/>
    </Grid>
</Window>
```


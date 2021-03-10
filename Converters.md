**Converter** sind kleine **Methoden** die im **View** Werte umwandeln, dies ist zu bevorzugen gegenüber das bereitstellen einer weiteren **Binding Property**.

### Beispiel Code

```c#
using System;
using System.Globalization;
using System.Windows.Data;

namespace Beispiel.Converters
{
    public class BoolInvertConverter : IValueConverter
    {
        public object Convert(object value, Type targetType, object parameter, CultureInfo culture)
        {
            if (value is bool)
            {
                return !(bool)value;
            }
            throw new Exception("value must be of type boolean");
        }

        public object ConvertBack(object value, Type targetType, object parameter, CultureInfo culture)
        {
            if (value is bool)
            {
                return !(bool)value;
            }
            throw new Exception("value must be of type boolean");
        }
    }
}
```

Hier wird einfach ein *bool* invertiert, da in **XAML** aus **C#** bekannte Lösungen nicht funktionieren, ist das hier nicht möglich ``{Binding !IsSet}``.



Damit diese **Converter** auch in der **View** verwendbar sind müssen diese dort definiert werden. Das kann man entweder in der jeweiligen **View**, was sich für spezifische **Converter** eignet oder Global in der **App.xaml**. 

```xaml
<Page x:Class="Beispiel.Views.MainPage"
      xmlns="http://schemas.microsoft.com/winfx/2006/xaml/presentation"
      xmlns:x="http://schemas.microsoft.com/winfx/2006/xaml"
      xmlns:mc="http://schemas.openxmlformats.org/markup-compatibility/2006" 
      xmlns:d="http://schemas.microsoft.com/expression/blend/2008" 
      xmlns:c="clr-namespace=Beispiel.Converters"
      mc:Ignorable="d" 
      d:DesignHeight="450" 
      d:DesignWidth="800">
    <Page.Ressources>
        <c:BoolInvertConverter x:Key="BoolInvertConverter"/>
    </Page.Ressources>
</Page>
```

```xaml
<Application x:Class="Beispiel.App"
             xmlns="http://schemas.microsoft.com/winfx/2006/xaml/presentation"
             xmlns:x="http://schemas.microsoft.com/winfx/2006/xaml"
             xmlns:c="clr-namespace:Beispiel.Converters"
             StartupUri="Views/MainWindowView.xaml">
    <Application.Resources>
        <c:BoolInverter x:Key="BoolInverter"/>        
    </Application.Resources>
</Application>
```



Nicht immer kann ein **Converter** die Umwandlung auch rückgängig machen, zum Beispiel, kann man aus einem *null* Wert ein *bool* Wert deduzieren (``!null = true`` oder ``null = false``), aber andersherum geht das nicht, da aus einem *bool* sich nicht der Ursprung erahnen lässt. Hier kann man einfach eine *Exception* werfen mit `` throw new NotImplementedException();``.
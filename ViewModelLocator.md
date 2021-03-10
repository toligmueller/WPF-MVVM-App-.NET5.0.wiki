Beim ViewModelLocator handelt es sich um eine Helfer-Klasse für die Zuweisung von ViewModels zu ihren Views.

#### Beispiel Code Basis

```XAML
<Page x:Class="Beispiel.Views.BeispielAView"
      xmlns="http://schemas.microsoft.com/winfx/2006/xaml/presentation"
      xmlns:x="http://schemas.microsoft.com/winfx/2006/xaml"
      xmlns:mc="http://schemas.openxmlformats.org/markup-compatibility/2006" 
      xmlns:d="http://schemas.microsoft.com/expression/blend/2008" 
      mc:Ignorable="d" 
      d:DesignHeight="450"
      d:DesignWidth="800"
      DataContext="{Binding BeispielAVM, Source={StaticResource Locator}}">
    <Grid>
        
    </Grid>
</Page>
```

```C#
using System;
using System.Windows;
using Microsoft.Extensions.DependencyInjection;
using Beispiel.Services;

namespace Beispiel.ViewModels
{
    public class ViewModelLocator
    {
        public IServiceProvider Services { get; }

        public BeispielAViewModelBeispielAVM => Services.GetService<BeispielAViewModel>();
        public BeispielBViewModelBeispielBVM => Services.GetService<BeispielBViewModel>();
        public BeispielCViewModelBeispielCVM => Services.GetService<BeispielCViewModel>();

        public ViewModelLocator()
        {
            Services = GetServices();
        }

        private static IServiceProvider GetServices()
        {
            IServiceCollection serviceCollection = new ServiceCollection();

            if (Application.Current.MainWindow == null)
            {
                serviceCollection.AddSingleton<IDemoService, FakeDemoService>();
            }
            else
            {
                serviceCollection.AddSingleton<IDemoService>(new DemoService());
            }

            serviceCollection.AddSingleton<BeispielAViewModel>();
            serviceCollection.AddTransient<BeispielBViewModel>();
            serviceCollection.AddScoped<BeispielCViewModel>();

            return serviceCollection.BuildServiceProvider();
        }
    }
}

```

Die Zuweisung in der View passiert hier:

![image-20210310084412547](https://user-images.githubusercontent.com/30302750/110595992-0a62aa00-817f-11eb-820a-c35110202673.png)

"BeispielAVM" wir im Locator im folgendem Teil definiert.

![image-20210310084359557](https://user-images.githubusercontent.com/30302750/110595968-0171d880-817f-11eb-904f-9182e0bedf02.png)

Dies ist aber nur die Zuweisung, damit diese dann auch beim Aufruf der View geladen werden müssen diese in der Methode "GetServices" aufgerufen werden.

![image-20210310084551323](https://user-images.githubusercontent.com/30302750/110595896-e901be00-817e-11eb-8a9d-c98365259eb7.png)

Dies kann auf unterschiedlicher weise passieren:

- `` AddSingelton``: Das ViewModel wird beim ersten Aufrufen einmalig geladen und immer wieder verwendet.
- `` AddTransient``: Das ViewModel wird jedes mal von neuem geladen wenn das zugehörige View Aufgerufen wird, sobald es nicht mehr verwendet wird kümmert sich der GC darum.
- ``AddScoped``: *Funktion noch unbekannt.*

Der ViewModelLocator kümmert sich aber nicht nur um die ViewModels, sondern auch die Services der ViewModels werden hier geladen, gleich wie schon bei den ViewModels.

Die Abhängigkeit eines ViewModels zu eine oder mehr Services wird über den Constructor des ViewModels definiert, sind diese im ViewModelLocator geladen werden die automatisch zugewiesen.

```c#
using Microsoft.Toolkit.Mvvm.ComponentModel;
using Beispiel.Services;

namespace Beispiel.Viemodels
{
    public class BeispielBViewModel
    {
        protected IDemoService _demoService;
        
	public BeispielBViewModel(IDemoService demoService)
        {
            _demoService = demoService;
        }
    }
}
```


#### Vorausgesetzte Lektüre

- [Basics](https://github.com/toligmueller/WPF-MVVM-App-.NET5.0/wiki/Basics)
- [FrameNavigationService](https://github.com/toligmueller/WPF-MVVM-App-.NET5.0/wiki/FrameNavigationService)

#

### MenuItem Model

````c#
using System;
using System.Windows;
using MahApps.Metro.Controls;
using System.ComponentModel;
using System.Collections.Generic;
using System.Runtime.CompilerServices;

namespace Beispiel.Models
{
    public class MenuItem : HamburgerMenuIconItem
    {
        public static readonly DependencyProperty NavigationDestinationProperty = DependencyProperty.Register(
            nameof(NavigationDestination), typeof(Uri), typeof(MenuItem), new PropertyMetadata(default(Uri))
            );
        public Uri NavigationDestination
        {
            get => (Uri)GetValue(NavigationDestinationProperty);
            set => SetValue(NavigationDestinationProperty, value);
        }

        public static readonly DependencyProperty NavigationTypeProperty = DependencyProperty.Register(
            nameof(NavigationType), typeof(Type), typeof(MenuItem), new PropertyMetadata(default(Type))
            );
        public Type NavigationType
        {
            get => (Type)GetValue(NavigationTypeProperty);
            set => SetValue(NavigationTypeProperty, value);
        }

        public bool IsNavigation = NavigationDestinationProperty != null;
    }
}
````

### View

```xaml
<mah:MetroWindow x:Class="Beispiel.MainWindow"
                 xmlns="http://schemas.microsoft.com/winfx/2006/xaml/presentation"
                 xmlns:x="http://schemas.microsoft.com/winfx/2006/xaml"
                 xmlns:d="http://schemas.microsoft.com/expression/blend/2008"
                 xmlns:mc="http://schemas.openxmlformats.org/markup-compatibility/2006"
                 xmlns:iconPacks="http://metro.mahapps.com/winfx/xaml/iconpacks"
                 xmlns:mah="http://metro.mahapps.com/winfx/xaml/controls"
                 xmlns:i="clr-namespace:System.Windows.Interactivity;assembly=System.Windows.Interactivity"
                 mc:Ignorable="d"
                 Title="Beispiel App"
                 Height="700" 
                 Width="900">
    <mah:MetroWindow.Resources>
        <ResourceDictionary>
            <!-- Menu Item Style -->
            <DataTemplate x:Key="MenuItemTemplate" 
                          DataType="{x:Type MenuItem}">
                <Grid Height="48">
                    <Grid.ColumnDefinitions>
                        <ColumnDefinition Width="{Binding RelativeSource={RelativeSource AncestorType={x:Type mah:HamburgerMenu}}, Path=CompactPaneLength, Mode=OneWay}" />
                        <ColumnDefinition />
                        <ColumnDefinition Width="40"/>
                    </Grid.ColumnDefinitions>
                    <!-- Icon -->
                    <ContentControl Grid.Column="0"
                                    HorizontalAlignment="Center"
                                    VerticalAlignment="Center"
                                    Content="{Binding Icon}"
                                    Focusable="False" />
                    <!-- Name -->
                    <TextBlock Grid.Column="1"
                               VerticalAlignment="Center"
                               FontSize="16"
                               Text="{Binding Label}" />
                </Grid>
            </DataTemplate>
        </ResourceDictionary>
    </mah:MetroWindow.Resources>

    <Grid>
        <mah:HamburgerMenu DisplayMode="CompactOverlay"
                           IsPaneOpen="False"
                           Content="{Binding NavigationService.Frame}"
                           ItemTemplate="{StaticResource MenuItemTemplate}"
                           ItemsSource="{Binding Menu}"
                           SelectedItem="{Binding SelectedMenuItem}"
                           OptionsItemTemplate="{StaticResource MenuItemTemplate}"
                           OptionsItemsSource="{Binding OptionsMenu}"
                           SelectedOptionsItem="{Binding SelectedMenuItem}">
            <i:Interaction.Triggers>
                <i:EventTrigger EventName="ItemInvoked">
                    <i:InvokeCommandAction Command="{Binding Mode=OneWay, Path=NavigateToCmd}"/>
                </i:EventTrigger>
            </i:Interaction.Triggers>
        </mah:HamburgerMenu>
    </Grid>
</mah:MetroWindow>
```

### ViewModel

```c#
using System;
using System.Collections.ObjectModel;
using System.Windows;
using Microsoft.Toolkit.Mvvm.ComponentModel;
using Microsoft.Toolkit.Mvvm.Input.Wpf;
using MahApps.Metro.IconPacks;

namespace Beispiel.ViewModels
{
    public class MainWindowViewModel : ObservableObject
    {
        public IFrameNavigationService FrameNavigationService { get;}
        
        public MainWindowViewModel(IFrameNavigationService frameNavigationService)
        {
            FrameNavigationService = frameNavigationService;
            
            Menu.Add(new Models.MenuItem()
            {
                Icon = new PackIconMaterial() { Kind = PackIconMaterialKind.Home },
                Label = "Home",
                NavigationType = typeof(Views.AboutPage),
                NavigationDestination = new Uri("Views/MainPageView.xaml", UriKind.RelativeOrAbsolute)
            });
            
            OptionsMenu.Add(new Models.MenuItem()
            {
                Icon = new PackIconMaterial() { Kind = PackIconMaterialKind.Cog },
                Label = "Einstellungen",
                NavigationType = typeof(Views.SettingsPage),
                NavigationDestination = new Uri("Views/SettingsPageView.xaml", UriKind.RelativeOrAbsolute)
            });
            OptionsMenu.Add(new Models.MenuItem()
            {
                Icon = new PackIconMaterial() { Kind = PackIconMaterialKind.Account },
                Label = "Über Uns",
                NavigationType = typeof(Views.AboutPage),
                NavigationDestination = new Uri("Views/AboutPageView.xaml", UriKind.RelativeOrAbsolute)
            });
        }

        public Utils.FrameNavigationService NavigationService { get; } = new Utils.FrameNavigationService(new Uri("Views/MainPageView.xaml", UriKind.RelativeOrAbsolute));

        private Models.MenuItem selectedMenuItem;
        public Models.MenuItem SelectedMenuItem
        {
            get => selectedMenuItem;
            set => SetProperty(ref selectedMenuItem, value);
        }

        private static readonly ObservableCollection<Models.MenuItem> appMenu = new ObservableCollection<Models.MenuItem>();
        public ObservableCollection<Models.MenuItem> Menu
        {
            get => appMenu;
        }

        private static readonly ObservableCollection<Models.MenuItem> appOptionsMenu = new ObservableCollection<Models.MenuItem>();
        public ObservableCollection<Models.MenuItem> OptionsMenu
        {
            get => appOptionsMenu;
        }

        public RelayCommand NavigateToCmd => new RelayCommand(
            () =>
            {
                if (SelectedMenuItem != null && SelectedMenuItem.IsNavigation)
                {
                    NavigationService.Navigate(SelectedMenuItem.NavigationDestination);
                }
            },
            () => true
        );
    }
}
```
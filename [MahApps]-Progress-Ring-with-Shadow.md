```XAML
<Border Background="#70000000"
        Margin="-10"
        Visibility="{Binding IsBusy, Converter={StaticResource BoolToVisibilityConverter}}">
	<Border.Effect>
	    <DropShadowEffect Opacity="2"/>
	</Border.Effect>
</Border>
<controls:ProgressRing Foreground="{DynamicResource MahApps.Brushes.Accent}"
                       IsActive="{Binding IsBusy}" />
```
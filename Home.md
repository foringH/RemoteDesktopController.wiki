# Using Remote Controller

### in XML file:
````
<Window x:Class="WPFRemoteController.MainWindow"
        xmlns="http://schemas.microsoft.com/winfx/2006/xaml/presentation"
        xmlns:x="http://schemas.microsoft.com/winfx/2006/xaml"
        Title="MainWindow" Height="966.641" Width="1310.075" Loaded="Window_Loaded">
    <Grid Name="grid1" Margin="0,10,-210,172">
        <Grid.ColumnDefinitions>
            <ColumnDefinition Width="425*"/>
            <ColumnDefinition Width="0*"/>
            <ColumnDefinition Width="79*"/>
        </Grid.ColumnDefinitions>
    </Grid>
</Window>
````
### Adding the Windows Form in XML:

1. Go to the Event of XML design file. 
2. Double click the Window_Loaded box. In the function add the following lines.
````
private void Window_Loaded(object sender, RoutedEventArgs e)
{
       // Create the interop host control.
       System.Windows.Forms.Integration.WindowsFormsHost host =
           new System.Windows.Forms.Integration.WindowsFormsHost();

        Form1 form = new Form1();
        form.TopLevel = false;

        // Assign the MaskedTextBox control as the host control's child.
        host.Child = form;
        this.grid1.Children.Add(host);
        }
````

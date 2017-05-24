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
2. Add the following lines:
````
using System.Windows.Forms;
using System.Windows.Forms.Integration; 
````
3. Double click the Window_Loaded box from the event of the main XML design file. In the function add the following lines:
````
private void Window_Loaded(object sender, RoutedEventArgs e)
{
       // Create the interop host control.
       System.Windows.Forms.Integration.WindowsFormsHost host =
           new System.Windows.Forms.Integration.WindowsFormsHost();

        Form1 form = new Form1();
        form.TopLevel = false;
        host.Child = form;

        // Add the interop host control to the Grid
        // control's collection of child controls.
        this.grid1.Children.Add(host);
}
````

### Making the Windows Form
1. Add reference to the AxMSTSCLib(Microsoft Terminal Service) & AxRDPCOMAPILib from the COM tab.
2. In the toolbox add the Microsoft Terminal Service.
3. Add the AxRDPViewer element in the form. 
4. Add a textbox to input the Connection String.
````
private TextBox textConnectionString;
private AxRDPCOMAPILib.AxRDPViewer axRDPViewer;
private Button button1;
````
5. Add a button to the form. In the button's event add the following to connect to the RDP Server. You can connect in two ways. If the server is password protected then you need to call takeProtectedControl with username & password (the password has to match with the server's password). If the server is open for all,then you just need to call the takeUnprotectedControl.
````
private void button1_Click_1(object sender, EventArgs e)
{
    takeUnprotectedControl();
}
````
6. To end the connection call the function disconnect.
````
public static void disconnect(AxRDPViewer display)
{
     display.Disconnect();
}
````
### Authentication & Password Protected Connection
The servers which have shared password protected invitation string,you need to provide the password to connect with those. Call the takeProtectedControl with username & password to connect with that pc. You can type any username string you want. But you must know the server's password beforehand.
````
public void takeProtectedControl(String userName,String password)
{
     try
     {
          Connect(textConnectionString.Text, this.axRDPViewer, userName, password); //you can type any username
     }
     catch (Exception)
     {
          MessageBox.Show("Unable to connect to the Server");
     }
}
````
For open connections that need no password,you can just call the function takeUnprotectedControl.
````
public void takeUnprotectedControl()
{
     try
     {
          Connect(textConnectionString.Text, this.axRDPViewer, "", "");
     }
     catch (Exception)
     {
         MessageBox.Show("Unable to connect to the Server");
     }
}
````


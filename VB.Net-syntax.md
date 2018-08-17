''''''''''''''Bubble, Tunel, Direct Event ''''''
'https://www.codeproject.com/Articles/464926/To-bubble-or-tunnel-basic-WPF-events
'https://docs.microsoft.com/en-us/dotnet/framework/wpf/advanced/routed-events-overview
'https://www.dotnetforall.com/handling-bubbling-tunneling-and-direct-events/
'https://www.tutorialspoint.com/wpf/wpf_routed_events.htm
'https://www.c-sharpcorner.com/article/routed-events-wpf-tree-structures-event-sequence-for-beginners/
'https://www.stevefenton.co.uk/2012/09/wpf-bubbling-a-command-from-a-child-view/


''''''''''''''Try catch'''''''''''''''''''''''''
 Private Sub MethodName()
	Try
		
	Catch ex As Exception
		Logger.LogException(ex)
	End Try
End Sub

Public Function FunctionName(param as Type) As Type
	Try
		Dim result As Type
		return result
	Catch ex As Exception
		return result
		Logger.LogException(ex)
	End Try	
End Function

''''''''''''''List
List(Of VideoFileData)

''''''''''''''Thread''''''''''''''''''''''''''''''
'All param inside Thread is local variable
Dim _threat As Thread = New Thread(Sub()

                             End Sub)
_threat.Start()
''''''''''''''Task''''''''''''''''''''''''''''''
 Task.Factory.StartNew(Sub()
			End Sub)

''''''''''''''Enum Type'''''''''''''''''''''''''
'get name of Enum
[Enum].GetName(GetType(MediaShare.FourCCValue), MyBase.m_VideoFccDec)

IsNot Nothing

''''''''''''''Property'''''''''''''''''''''''''
Public Property FlyoutWorkSpace As FlyLayoutPanel
	Get
		Return _FlyoutWorkSpace
	End Get
	Set(value As FlyLayoutPanel)
		_FlyoutWorkSpace = value
		AddFlyoutWorkSpaceEvenHandlers()
	End Set
End Property

Public Overrides Function GetDesiredTransform(transform As GeneralTransform) As GeneralTransform
	Dim result As GeneralTransformGroup = New GeneralTransformGroup()
	result.Children.Add(MyBase.GetDesiredTransform(transform))
	result.Children.Add(New TranslateTransform(Me._offsetLeft, Me._offsetTop))
	Return result
End Function

 Public Property PlayListView As PlaylistView
            Get
                Return _playlistView
            End Get
            Set(value As PlaylistView)
                _playlistView = value
                'AddHandler _playlistView.PlaySelectedVideoItem, AddressOf VideoWorskSpace.PlaySelectedVideoItem                
            End Set
        End Property


 Dim lst As List(Of VideoFileData) = lvView.SelectedItems.Cast(Of VideoFileData).ToList()
 
 Dim item As VideoFileData = lvView.SelectedItem
 
 For Each item As VideoFileData In lvView.Items
	CType(item, VideoFileData).Selected = False
Next

'------------------Add event handler--------------------
Sub ftpClient_UploadFileCompleted(sender As Object, e As UploadFileCompletedEventLibArgs) Handles ftpClient.UploadFileCompleted
    ' ...
End Sub


AddHandler vc.Player.SelectedPanelFocusEvent, AddressOf GeneralPlayerPlus_SelectedPanelFocusEvent

Module Module1

    Delegate Sub EventHandler()
    Event _show As EventHandler

    Sub Main()
        ' Use AddHandler to attach two EventHandlers to Event.
        AddHandler _show, New EventHandler(AddressOf Important1)
        AddHandler _show, New EventHandler(AddressOf Important2)

        ' Use RaiseEvent to run all handlers for this event.
        RaiseEvent _show()
    End Sub

    Sub Important1()
        ' Do something important.
        Console.WriteLine("Important1")
    End Sub

    Sub Important2()
        ' Do something else that is also important.
        Console.WriteLine("Important2")
    End Sub

End Module

'---------------Convert type

var.ToString() is going to give you the string representation of an object, regardless of what type it is. Use this if var is not a string already.
CStr(var) is the VB string cast operator. I'm not a VB guy, so I would suggest avoiding it, but it's not really going to hurt anything. I think it is basically the same as CType.
CType(var, String) will convert the given type into a string, using any provided conversion operators.
DirectCast(var, String) is used to up-cast an object into a string. If you know that an object variable is, in fact, a string, use this. This is the same as (string)var in C#.

TryCast (as mentioned by @NotMyself) is like DirectCast, but it will return Nothing if the variable can't be converted into a string, rather than throwing an exception. 
This is the same as var as string in C#. The TryCast page on MSDN has a good comparison, too.




AddHandler lpp.ReachEndOfFile, AddressOf AutoNextFile


'-----------------Handle event by code
'https://www.codeproject.com/Articles/229122/Add-Custom-Event-To-A-Class-in-VB-Net
'https://www.codeproject.com/Articles/5041/Step-by-Step-Event-handling-in-VB-NET
'https://stackoverflow.com/questions/10319121/how-to-add-event-handler-to-local-variable-in-vb-net
 Private Sub ControlGotFocus(ByVal sender As Object, ByVal e As EventArgs)
        m_BackgroundPanel.Focus()
    End Sub
Private Sub SetEventFocusForChildControl(control As Control)
	'Set focus event here
	AddHandler control.MouseDown, AddressOf ControlGotFocus
	If control.HasChildren Then
		' Recursively call this method for each child control.
		Dim childControl As Control
		For Each childControl In control.Controls
			SetEventFocusForChildControl(childControl)
		Next childControl
	End If
End Sub

'-----------Foreach add handler--------------------
 For i = 0 To MaxNumThumbNails - 1	
	AddHandler picTemp.m_picbox.Click, AddressOf OnSelectThumbNailPicBox
Next



'***************
'http://nthoai.blogspot.com/2009/02/memory-management-in-dot-net.html
'**************Main Trigger on wpf	 Property triggers, event triggers and data triggers.**************
	'http://www.wpf-tutorial.com/styles/trigger-datatrigger-event-trigger/
	'https://docs.microsoft.com/en-us/dotnet/framework/wpf/controls/styling-and-templating
	'https://www.codeproject.com/Articles/140623/WPF-Tutorial-Styles-Triggers-Animation
'Control Template
'Data Template
'Triggers are a set of styles that work on a particular condition. You can think Trigger as a part of Style which will be set only when the Condition defined for the Trigger is met.
'There are few types of Triggers :
		+	Property Trigger : Will be set only when the DependencyProperty of a certain object has been set to a Value.
		+	Data Trigger : Will work for any normal Properties using on Binding.
		+	Event Trigger : Will work only when some event is triggered from the control.

'Multi trigger, Multidata trigger
	'http://www.wpf-tutorial.com/styles/multi-triggers-multitrigger-multidatatrigger/
' IvalueConverter
	'http://www.wpf-tutorial.com/data-binding/value-conversion-with-ivalueconverter/
	
	BackgroundWorker?
	
<TextBlock Text="Hello, styled world!" FontSize="28" HorizontalAlignment="Center" VerticalAlignment="Center">
	<TextBlock.Style>
		<Style TargetType="TextBlock">
			<Setter Property="Foreground" Value="Blue"></Setter>
			<Style.Triggers>
				'Trigger type
				<Trigger Property="IsMouseOver" Value="True">
					<Setter Property="Foreground" Value="Red" />
					<Setter Property="TextDecorations" Value="Underline" />
				</Trigger>
				'Data Trigger type
				<DataTrigger Binding="{Binding ElementName=cbSample, Path=IsChecked}" Value="True">'cbSample is combobox
					<Setter Property="Text" Value="Yes!" />
					<Setter Property="Foreground" Value="Green" />
				</DataTrigger>
				'Event Trigger type
				<EventTrigger RoutedEvent="MouseEnter">
					<EventTrigger.Actions>
						<BeginStoryboard>
							<Storyboard>
								<DoubleAnimation Duration="0:0:0.300" Storyboard.TargetProperty="FontSize" To="28" />'change fontsize when mouse enter textbox
							</Storyboard>
						</BeginStoryboard>
					</EventTrigger.Actions>
				</EventTrigger>
			</Style.Triggers>
		</Style>
	</TextBlock.Style>
</TextBlock>

'*******************************BackgroundWorker*************************************************
'https://yinyangit.wordpress.com/2011/06/16/csharp-thread-backgroundworker/
1.Add following using: using System.ComponentModel;
2.Declare background worker:
		private readonly BackgroundWorker worker = new BackgroundWorker();
3.Subscribe to events:
		worker.DoWork += worker_DoWork;
		worker.RunWorkerCompleted += worker_RunWorkerCompleted;
4.Implement two methods:

		private void worker_DoWork(object sender, DoWorkEventArgs e)
		{
		   // run all background tasks here
		}

		private void worker_RunWorkerCompleted(object sender, RunWorkerCompletedEventArgs e)
		{
		  //update ui once worker complete his work
		}
5.Run worker async whenever your need.
		worker.RunWorkerAsync();
		
		
'*******************************how to get private value of base class 
https://stackoverflow.com/questions/32184402/get-protected-property-value-of-base-class-using-reflections
http://dotnetfollower.com/wordpress/2012/12/c-how-to-set-or-get-value-of-a-private-or-internal-property-through-the-reflection/


detect image loaded completed
'https://stackoverflow.com/questions/46587360/mvvm-wpf-fire-command-when-image-has-been-loaded-on-loaded-event
'https://www.i-programmer.info/programming/wpf-workings/520-bitmapimage-and-local-files-.html

Visual Studio Evolution 2013 - Performance and Diagnostics with VS2013 (Adrew Pardoe) | Microsoft

'Get private variable of base class
_classVariable.GetType().BaseType.GetField("private_variable_name", BindingFlags.NonPublic Or BindingFlags.Instance).GetValue(_classVariable)

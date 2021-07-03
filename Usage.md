### Add required style to App.axaml

```XAML
Application.Styles>
    <StyleInclude Source="avares://Avalonia.Themes.Default/DefaultTheme.xaml"/>`
    <StyleInclude Source="avares://Avalonia.Themes.Default/Accents/BaseLight.xaml"/>`
    <StyleInclude Source="avares://Mvolonia.Controls/Themes/Default.axaml"/>`
</Application.Styles>
```

## GroupableListBox

### Basic Grouping and Sorting

`MainWindow.xaml`
```XAML
<Window xmlns="https://github.com/avaloniaui"
        xmlns:x="http://schemas.microsoft.com/winfx/2006/xaml"
        xmlns:d="http://schemas.microsoft.com/expression/blend/2008"
        xmlns:mc="http://schemas.openxmlformats.org/markup-compatibility/2006"
        mc:Ignorable="d" d:DesignWidth="800" d:DesignHeight="450"
        x:Class="ControlCatalog.MainWindow"
        xmlns:mvo="clr-namespace:Mvolonia.Controls;assembly=Mvolonia.Controls"
        Title="ControlCatalog">
    <mvo:GroupableListBox Items="{Binding GroupedEmployees}">
        <mvo:GroupableListBox.ItemTemplate>
            <DataTemplate>
                <DockPanel>
                    <TextBlock DockPanel.Dock="Left" Text="{Binding SecondName}" Margin="0, 0, 5, 0" />
                    <TextBlock Text="{Binding FirstName}" />
                </DockPanel>
            </DataTemplate>
        </mvo:GroupableListBox.ItemTemplate>
    </mvo:GroupableListBox>
</Window>
```

`Employee.cs`
```C#
namespace ControlCatalog.Models
{
    public class Employee
    {
        public Employee(string firstName, string secondName, string company, string gender)
        {
            FirstName = firstName;
            SecondName = secondName;
            Company = company;
            Gender = gender;
        }

        public string Company { get; }

        public string SecondName { get; }

        public string FirstName { get; }

        public string Gender { get; }
    }
}
```

`MainWindowViewModel.cs`
```C#
namespace ControlCatalog.ViewModels
{
    public class MainWindowViewModel : ViewModelBase
    {
        private static CollectionView CreateGroupedEmployees(IEnumerable employees)
        {      
            var collectionView = new CollectionView(employees);
            collectionView.GroupDescriptions.Add(new PropertyGroupDescription(nameof(Employee.Company)));
            collectionView.SortDescriptions.Add(SortDescription.FromPropertyName(nameof(Employee.SecondName)));
            return collectionView;
        }

        private readonly AvaloniaList<Employee> _employees = new();
  

        public MainWindowViewModel()
        {
            GroupedEmployees = CreateGroupedEmployees(_employees);
            FillDefaultEmployees();
        }

        public CollectionView GroupedEmployees { get; }

        private void FillDefaultEmployees()
        {
            var toAdd = new List<Employee>
            {
                new Employee("Ivan", "Ivanov", "Roga & Kopyta", "Male"),
                new Employee("Petr", "Petrov", "Roga & Kopyta", "Male"),
                new Employee("Raisa", "Ivanovna", "Roga & Kopyta", "Female"),
                new Employee("Petr", "Ivanov", "Only Male Company", "Male"),
                new Employee("Elena", "Petrovna", "Only Female Company", "Female")
            };
            _employees.AddRange(toAdd);
        }
    }
}  
```
# 📁 SimpleExplorer - File Manager

A simple yet functional file manager built on Windows Forms with navigation, file and folder operations, and multiple view modes.

## 📋 Description

SimpleExplorer is a lightweight file manager inspired by Windows Explorer, providing an intuitive interface for navigating and managing files and folders on your system.

## ✨ Features

- **Dual-pane Navigation**: Tree view for folders, list view for files
- **File Operations**: Create, delete, rename files and folders
- **Multiple Views**: Details, List, Small Icons, Large Icons
- **Navigation**: Back, Forward, Up, Address bar
- **Sorting**: Sort by name, size, type, date modified
- **Properties**: View file and folder properties
- **Context Menus**: Right-click for quick actions
- **Keyboard Shortcuts**: Quick access to all functions
- **Status Bar**: Item count, total size, current path

## 🚀 Functionality

### Navigation
- **Tree View**: Browse folder hierarchy on the left
- **Address Bar**: Enter or paste any path
- **Navigation Buttons**: Back, Forward, Up
- **History**: Back and forward navigation history

### File Operations
- **New Folder** (Ctrl+Shift+N)
- **New File** (Ctrl+N)
- **Delete** (Delete key)
- **Rename** (F2)
- **Open** (Double-click or Enter)
- **Properties** (Alt+Enter)

### View Modes
- **Details**: Full information with columns
- **List**: Simple list view
- **Small Icons**: Compact icon view
- **Large Icons**: Detailed icon preview

### Sorting
- Click column headers to sort
- Toggle between ascending/descending
- Smart sorting for size and date columns

### Context Menus
- **ListView**: Open, Delete, Rename, Properties, New Folder, New File, Refresh
- **TreeView**: Expand All, Collapse All, Refresh

## ⌨️ Keyboard Shortcuts

| Shortcut | Action |
|----------|--------|
| `Ctrl + N` | New File |
| `Ctrl + Shift + N` | New Folder |
| `Delete` | Delete Selected |
| `F2` | Rename Selected |
| `F5` | Refresh |
| `Alt + Enter` | Properties |
| `Alt + F4` | Exit |
| `Enter` | Open Selected |
| `Backspace` | Go Up |

## 🛠 System Requirements

### Operating System
- Windows 10 or Windows 11
- .NET Framework 4.6.1+ / .NET Core 3.1 / .NET 5.0+

### Dependencies
- Microsoft.VisualBasic (for InputBox dialogs)

## 📦 Installation

### 1. Create a new project
```bash
# Create a new Windows Forms App
dotnet new winforms -n SimpleExplorer
cd SimpleExplorer
```

### 2. Add required package
```bash
# Install Microsoft.VisualBasic for InputBox
dotnet add package Microsoft.VisualBasic
```

### 3. Add source files
- Replace `Form1.Designer.cs` with the provided code
- Replace `Form1.cs` with the provided code
- Replace `Program.cs` with the provided code

### 4. Build and run
```bash
dotnet build
dotnet run
```

## 🎯 Project Structure

```
SimpleExplorer/
├── Form1.cs                 # Main application logic
├── Form1.Designer.cs        # UI component layout
├── Program.cs               # Application entry point
└── SimpleExplorer.csproj    # Project file with dependencies
```

## 🔧 Key Components

### Form1.cs
- Directory navigation
- File and folder operations
- TreeView and ListView management
- Sorting and view modes
- Navigation history
- Context menus

### Form1.Designer.cs
- UI controls definition
- Menu strip configuration
- Tool strips with text buttons
- Split container layout
- Status bar

## 📊 Technical Details

### Core Components
- **TreeView**: Folder hierarchy navigation
- **ListView**: File and folder display with multiple views
- **SplitContainer**: Resizable dual-pane layout
- **ImageList**: Icons for files and folders

### Key Classes and Dependencies
- `DirectoryInfo` / `FileInfo`: File system operations
- `DriveInfo`: Drive enumeration
- `Path`: Path manipulation
- `Interaction.InputBox`: Simple input dialogs

### Sorting Implementation
- Custom `ListViewItemComparer` class
- Support for all column types
- Smart sorting for size and date
- Ascending/descending toggle

## 🎨 User Interface

### Menu Bar
- **File**: New Folder, New File, Delete, Rename, Exit
- **View**: Details, List, Small Icons, Large Icons, Refresh
- **Tools**: Properties
- **Help**: About

### Tool Bar (Text Buttons)
- ◄ Back | ► Forward | ▲ Up | ↻ Refresh | New Folder | Delete | Properties

### Address Bar
- Address: [ComboBox with path] [Go Button]

### Main Area (Split Container)
- **Left Panel**: Tree View (Folder navigation)
- **Right Panel**: List View (File/Folder display)

### Status Bar
- Items: [count]
- Size: [total size]
- Path: [current directory]

## ⚠️ Important Notes

1. **First Run**: Starts in My Documents folder
2. **File Operations**: Deletion is permanent (no Recycle Bin)
3. **Permissions**: May require admin rights for system folders
4. **Performance**: Large directories may load slowly
5. **Encoding**: Uses system default encoding

## 🐛 Troubleshooting

### Common Issues

**Error: "Cannot find Microsoft.VisualBasic"**
```bash
dotnet add package Microsoft.VisualBasic
```

**Error: "Access Denied"**
- Run as Administrator
- Check folder permissions
- Avoid system protected folders

**Error: "Path too long"**
- Maximum path length is 260 characters
- Use shorter directory names

**Error: "Directory not found"**
- Path may have been deleted or moved
- Refresh the view

### Debug Tips
- Check Windows Event Viewer for exceptions
- Use try-catch blocks for file operations
- Verify file paths and permissions
- Test with small directories first

## 🔮 Future Enhancements

- [ ] File search functionality
- [ ] Copy/Paste operations
- [ ] Drag and drop support
- [ ] File preview
- [ ] ZIP archive support
- [ ] Dark mode theme
- [ ] Quick access toolbar
- [ ] File type associations
- [ ] Network drives support
- [ ] Multiple file selection operations

## 📄 License

This project is provided as-is for educational and development purposes.

## 👥 Contributing

Feel free to fork and enhance this project. Suggestions and improvements are welcome!

## 📞 Support

For issues and questions:
1. Check the troubleshooting section above
2. Verify all NuGet packages are properly installed
3. Review the code for any custom modifications
4. Ensure proper .NET Framework version

---

**Built with ❤️ using .NET Windows Forms**

## 📷 Application Preview

```
┌─────────────────────────────────────────────────────────────────┐
│ File  View  Tools  Help                                        │
├─────────────────────────────────────────────────────────────────┤
│ ◄  ►  ▲  ↻  New Folder  Delete  Properties                    │
├─────────────────────────────────────────────────────────────────┤
│ Address: C:\Users\Username\Documents        [Go]              │
├──────────────┬──────────────────────────────────────────────────┤
│ This PC      │ Name         │ Size   │ Type      │ Modified   │
│ ├─C: (System)│ Documents    │        │ Folder    │ 01/01/2024 │
│ ├─D: (Data)  │ Project1    │        │ Folder    │ 01/02/2024 │
│ ├─E: (Backup)│ Readme.txt  │ 2 KB   │ TXT File  │ 01/03/2024 │
│ └─F: (USB)   │ image.png   │ 150 KB │ PNG File  │ 01/04/2024 │
│              │ setup.exe   │ 1.2 MB │ EXE File  │ 01/05/2024 │
│              │             │        │           │            │
├──────────────┴──────────────────────────────────────────────────┤
│ Items: 25  │  Size: 15.6 MB  │  C:\Users\Username\Documents   │
└─────────────────────────────────────────────────────────────────┘
```

## 🔄 Navigation Flow

```
Start → My Documents
  ↓
Browse Folders (TreeView)
  ↓
Select Directory → Load Files (ListView)
  ↓
Double-click Folder → Navigate Into
Double-click File → Open with Default App
  ↓
Back/Forward → History Navigation
  ↓
Up → Parent Directory
  ↓
Address Bar → Direct Navigation
```

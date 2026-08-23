# ProyectoContactos - Contact Management Application

## Project Overview
**ProyectoContactos** is a Windows Forms application developed in C# that serves as a foundational template for a contact management system. Currently, it provides a basic shell with a single form, ready to be expanded into a fully functional address book or contact manager. The application uses the .NET Framework with Windows Forms for the user interface, and it is structured to support future integration with databases or other data storage solutions.

## Technologies Used
- **C#** - Primary programming language
- **.NET 10.0** - Target framework (Windows-specific)
- **Windows Forms** - UI framework for desktop applications
- **Visual Studio** - Recommended IDE for development
- **.NET SDK** - Build and runtime environment

## Project Structure
```
ProyectoContactos/
├── ProyectoContactos.csproj          # Project file with SDK properties
├── Program.cs                        # Application entry point
├── Form1.cs                          # Main form code-behind
├── Form1.Designer.cs                 # Designer-generated code (UI components)
└── Form1.resx                        # Resource file (localizable strings, icons, etc.)
```

### File Descriptions
- **`Program.cs`**: Contains the `Main` method that initializes the application and runs the main form (`Form1`). It includes the `[STAThread]` attribute and calls `ApplicationConfiguration.Initialize()` to apply modern settings.
- **`Form1.cs`**: Partial class that houses the form's logic. Currently empty, but intended to be populated with event handlers, data operations, and business logic.
- **`Form1.Designer.cs`**: Auto-generated code that creates and configures all UI controls. Modifications here are overwritten by the designer; custom code should go in `Form1.cs`.
- **`Form1.resx`**: XML resource file storing metadata, strings, icons, and other embedded resources used by the form.
- **`ProyectoContactos.csproj`**: Project file specifying the output type (`WinExe`), target framework (`net10.0-windows`), and enabling Windows Forms support.

## Getting Started

### Prerequisites
- [.NET 10.0 SDK](https://dotnet.microsoft.com/download/dotnet/10.0) (or later)
- Visual Studio 2022 (or any compatible IDE with .NET support)

### Build and Run
1. **Clone the repository**:
   ```bash
   git clone https://github.com/your-username/ProyectoContactos.git
   cd ProyectoContactos
   ```

2. **Restore dependencies** (if any):
   ```bash
   dotnet restore
   ```

3. **Build the solution**:
   ```bash
   dotnet build --configuration Release
   ```

4. **Run the application**:
   ```bash
   dotnet run
   ```
   Alternatively, open the `.csproj` in Visual Studio and press `F5` to debug.

## Current Features
- Empty Windows Form with default layout.
- Ready-to-use project structure for a contact manager.
- Application entry point configured with modern high-DPI support.


## Development Notes

### Project Configuration
- **Target Framework**: `.NET 10.0-windows` ensures compatibility with Windows Forms.
- **Nullable Reference Types**: Enabled (`<Nullable>enable</Nullable>`) for better null safety.
- **Implicit Usings**: Enabled to reduce boilerplate.

### Adding Controls
To add new controls (buttons, textboxes, data grids), use the Visual Studio Designer or manually modify `Form1.Designer.cs` (not recommended). Always add event handlers and logic in `Form1.cs`.

### Resource Management
The `.resx` file is automatically managed by Visual Studio. Use it for localizable strings, images, and icons.

## This project is merely to practice a basic Forms app, use it however you want.

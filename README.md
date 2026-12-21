Trên máy offline, giải nén file EF_Packages.zip ra một đường dẫn cố định, ví dụ: C:\LocalNuget (trên Windows) hoặc /home/user/LocalNuget (trên Linux).

Bạn có thể cài vào dự án ASP.NET Core bằng 1 trong 2 cách:

Cách A: Dùng dòng lệnh (CLI)
Mở terminal tại thư mục chứa file .csproj của dự án và chạy:

dotnet add package Microsoft.EntityFrameworkCore --source C:\LocalNuget

dotnet add package Microsoft.EntityFrameworkCore.SqlServer --source C:\LocalNuget

dotnet add package Microsoft.EntityFrameworkCore.Tools --source C:\LocalNuget

Cách B: Dùng giao diện Visual Studio
1. Vào Tools -> NuGet Package Manager -> Package Manager Settings -> Package Sources.
2. Bấm dấu + màu xanh, đặt tên là OfflineSource, phần Source trỏ tới thư mục C:\LocalNuget -> bấm Update -> OK.
3. Mở Manage NuGet Packages for Solution, ở góc trên bên phải mục Package source, chọn OfflineSource thay vì nuget.org, sau đó tìm và bấm Install 3 gói trên như bình thường.

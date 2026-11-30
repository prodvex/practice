# Локальный запуск API

Понадобятся .NET 8 SDK и SQL Server Express или Developer. Для редактирования и запуска SQL-скриптов подойдёт SQL Server Management Studio.

1. Выполните в SQL Server сначала `database/schema.sql`, затем `database/seed.sql`. Скрипты создают базу `GamingClub` и добавляют синтетические места и тарифы.
2. Укажите адрес своего SQL Server в переменной окружения. Для JWT задайте локальный секрет длиной не менее 32 байт. Пример для PowerShell:

   ```powershell
   $env:ConnectionStrings__GamingClub = 'Server=localhost\SQLEXPRESS;Database=GamingClub;Trusted_Connection=True;TrustServerCertificate=True'
   $secretBytes = New-Object byte[] 32
   $rng = [Security.Cryptography.RandomNumberGenerator]::Create()
   try { $rng.GetBytes($secretBytes) } finally { $rng.Dispose() }
   $env:GAMINGCLUB_JWT_SECRET = [Convert]::ToBase64String($secretBytes)
   $env:ASPNETCORE_ENVIRONMENT = 'Development'
   dotnet run --project src/GamingClub.API --urls http://localhost:5080
   ```

3. Откройте `http://localhost:5080/swagger`. Проверьте `GET /health`, затем `GET /api/seats` и `GET /api/tariffs`. Для записи зарегистрируйтесь через `POST /api/auth/register` и передайте полученный JWT с заголовком `Authorization: Bearer <token>`. `POST /api/bookings` принимает только будущие интервалы. Конфликт возвращает HTTP 409.

Режим Development с маршрутами `/api/dev/*` запускайте только локально. Строку подключения и секрет храните в переменных окружения.

## Тесты

```powershell
dotnet test tests/GamingClub.Tests/GamingClub.Tests.csproj
```

Для SQL-сценариев требуется отдельный экземпляр или выделенная тестовая база `GamingClubTest_18`. Укажите строку подключения в `GAMINGCLUB_TEST_SQL_CONNECTION` и примените схему:

```powershell
dotnet run --project tools/GamingClub.DbBootstrap -- database/schema-integration-tests.sql
dotnet test tests/GamingClub.Tests/GamingClub.Tests.csproj
```

Без строки подключения SQL-сценарии пропускаются. Сценарий GitHub Actions поднимает тестовый SQL Server в отдельном контейнере.

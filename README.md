# RaceDay — Part 3: MVC Web Application

> Full-stack ASP.NET Core MVC front end for the RaceDay event management platform, built on the Part 2 RESTful API.

---

## System Description

**RaceDay** is a web-based event management platform for South Africa's road running, walking and cycling community. This Part 3 MVC application consumes the Part 2 API and delivers a clean, role-aware interface for two user types:

| Role | Capabilities |
|------|-------------|
| **Organiser** | Dashboard with stats · Create / edit / delete events · Upload event banners (Azure Blob) · Manage categories · View participant enrolments · Capture finish times and positions |
| **Participant** | Browse & filter upcoming events · Enrol in events · View personal enrolments · Track race history (finish times, positions) · Update profile + upload profile picture (Azure Blob) |

---

## Prerequisites

- [.NET 8 SDK](https://dotnet.microsoft.com/download/dotnet/8)
- RaceDay Part 2 API running (default: `https://localhost:50797`)
- Azure Storage account (for image uploads — optional for local testing)
- Docker (optional)

---

## Setup Instructions

### 1. Configure the API base URL

Edit `RaceDay.MVC/appsettings.json`:

```json
{
  "ApiBaseUrl": "https://localhost:50797/",
  "AzureStorage": {
    "ConnectionString": "YOUR_AZURE_STORAGE_CONNECTION_STRING",
    "ContainerName": "raceday-images"
  }
}
```

### 2. Run the Part 2 API first

```bash
# In the Part 2 folder:
dotnet run --project RaceDayAPI
```

### 3. Run the MVC application

```bash
cd RaceDay.MVC
dotnet run
```

The application will be available at `http://localhost:5001` (or the port shown in the terminal).

---

## Docker Instructions

### Build the image

```bash
docker build -t raceday-mvc .
```

### Run with Docker

```bash
docker run -d \
  -p 8080:8080 \
  -e ApiBaseUrl=http://host.docker.internal:5000 \
  -e AzureStorage__ConnectionString=YOUR_CONNECTION_STRING \
  -e AzureStorage__ContainerName=raceday-images \
  --name raceday-mvc \
  raceday-mvc
```

App will be accessible at `http://localhost:8080`.

> **Note:** Use `host.docker.internal` (Windows/Mac) or your machine's IP (Linux) so the container can reach the API running on your host.

---

## Project Structure

```
RaceDay_Part3/
├── RaceDay.MVC/
│   ├── Controllers/
│   │   ├── AccountController.cs     # Login, Register, Logout
│   │   ├── HomeController.cs        # Events browse + Organiser dashboard
│   │   ├── EventsController.cs      # CRUD events + banner upload
│   │   ├── CategoriesController.cs  # Manage categories
│   │   ├── EnrolmentsController.cs  # Enrol / cancel / view participants
│   │   ├── ResultsController.cs     # Capture & view results
│   │   └── ProfileController.cs     # View & update profile
│   ├── Models/
│   │   └── ViewModels.cs            # All DTOs and ViewModels
│   ├── Services/
│   │   ├── ApiService.cs            # Typed HttpClient wrapping all API calls
│   │   ├── BlobStorageService.cs    # Azure Blob Storage uploads
│   │   └── SessionHelper.cs        # Session key constants + extensions
│   ├── Views/
│   │   ├── Account/                 # Login, Register, AccessDenied
│   │   ├── Home/                    # Index (events browse), Dashboard
│   │   ├── Events/                  # Details, Create, Edit, Manage
│   │   ├── Categories/              # Index (manage categories)
│   │   ├── Enrolments/              # Index (my enrolments), EventParticipants
│   │   ├── Results/                 # Index (my results), Capture
│   │   ├── Profile/                 # Index (view & edit profile)
│   │   └── Shared/                  # _Layout.cshtml, _ValidationScripts
│   ├── wwwroot/
│   │   ├── css/site.css             # Full RaceDay dark theme design system
│   │   └── js/site.js              # Alert auto-dismiss, confirm dialogs
│   ├── Program.cs
│   └── appsettings.json
├── Dockerfile
├── .github/workflows/ci.yml
└── README.md
```

---

## Key Design Decisions

- **No direct DB access** — all data operations go through the Part 2 API via `ApiService` (typed `HttpClient`)
- **Session-based auth** — login sets a server-side session; role is read on every request to gate navigation and pages
- **Azure Blob Storage** — event banners and profile pictures are uploaded via `BlobStorageService` and the URL stored via the API
- **Role-separated UI** — Organisers see Dashboard/Events/Categories/Participants; Participants see Browse/Enrolments/Results/Profile

---

## CI/CD

GitHub Actions workflow (`.github/workflows/ci.yml`) runs on every push:
1. Restores NuGet packages
2. Builds in Release mode
3. Verifies required files (Dockerfile, README, Controllers, Views)
4. Publishes the app
5. Builds the Docker image

📸 **CI screenshot:** *(<img width="1240" height="549" alt="image" src="https://github.com/user-attachments/assets/d8652784-9b97-4775-9038-1e77dfd9ad92" />
)*

---

## Video Presentation

🎥 **YouTube link:** *((https://youtu.be/X1AmDuIVn2w))*

---

## Roles Summary

**Organiser**
- Full event lifecycle management (create, edit, delete)
- Upload event banner images to Azure Blob Storage
- Manage event categories
- View all participants for each event
- Capture finish times and positions after an event

**Participant**
- Browse and filter all upcoming events
- Enrol in events with one click
- View personal enrolment history with status indicators
- View complete race history with finish times and positions
- Update profile details and upload profile picture

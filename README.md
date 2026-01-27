# SUST Shah Paran Hall Meal Management System

A complete Android application for managing meal records for students in Shah Paran Hall at Shahjalal University of Science and Technology (SUST).

## Features

### Student Features
- Student registration and login
- Personal profile management (Name, Registration No, Department, Hall, Phone, Email)
- View monthly meal schedule
- View personal meal history
- Mark meals during specific time slots (Breakfast / Lunch / Dinner)
- View current meal balance and remaining meals
- Monthly meal limit enforcement

### Admin Features
- Admin login (secure access)
- Set and update meal rate (cost per meal)
- Define meal time windows for each meal type
- Set monthly meal limits
- View all registered students
- View monthly meal reports with cost calculations
- Calculate total monthly meal cost per student

## Technical Stack

- **Language**: Java (100% Java, no Kotlin)
- **Architecture**: MVVM (Model-View-ViewModel)
- **Database**: Room (SQLite)
- **UI**: XML layouts with Material Design
- **Authentication**: Local authentication using email + password
- **Session Management**: SharedPreferences
- **Lists**: RecyclerView with custom adapters

## Project Structure

```
app/
├── src/
│   └── main/
│       ├── java/com/sust/mealmanagement/
│       │   ├── data/
│       │   │   ├── dao/              # Data Access Objects
│       │   │   ├── entities/         # Room entities
│       │   │   └── database/         # AppDatabase
│       │   ├── repository/           # Repository classes
│       │   ├── viewmodel/            # ViewModels
│       │   ├── ui/
│       │   │   ├── activities/       # All Activities
│       │   │   └── adapters/         # RecyclerView adapters
│       │   └── utils/                # Utility classes
│       ├── res/
│       │   ├── layout/               # XML layouts
│       │   ├── menu/                 # Menu files
│       │   └── values/               # Strings, colors, themes
│       └── AndroidManifest.xml
│   └── build.gradle
├── build.gradle
└── settings.gradle
```

## Setup Instructions

### Prerequisites
- Android Studio (latest version recommended)
- JDK 8 or higher
- Android SDK (API 24 minimum, API 34 target)

### Installation Steps

1. **Clone or Download the Project**
   - Extract the project to your desired location

2. **Open in Android Studio**
   - Launch Android Studio
   - Select "Open an Existing Project"
   - Navigate to the project folder and select it

3. **Sync Gradle**
   - Android Studio will automatically sync Gradle files
   - Wait for the sync to complete
   - If prompted, accept any SDK license agreements

4. **Build the Project**
   - Go to `Build` → `Make Project` or press `Ctrl+F9` (Windows/Linux) or `Cmd+F9` (Mac)
   - Wait for the build to complete

5. **Run the Application**
   - Connect an Android device or start an emulator
   - Click the "Run" button or press `Shift+F10` (Windows/Linux) or `Ctrl+R` (Mac)
   - Select your device/emulator and click OK

## Default Admin Credentials

The app automatically creates a default admin user on first launch:

- **Email**: `admin@sust.edu`
- **Password**: `admin123`

**Important**: Change the admin password after first login for security.

## Building APK

### Debug APK
1. Go to `Build` → `Build Bundle(s) / APK(s)` → `Build APK(s)`
2. Wait for the build to complete
3. Click "locate" in the notification to find the APK
4. The APK will be in `app/build/outputs/apk/debug/app-debug.apk`

### Release APK
1. Go to `Build` → `Generate Signed Bundle / APK`
2. Select "APK" and click Next
3. Create a new keystore or use existing one
4. Fill in the keystore information
5. Select "release" build variant
6. Click Finish
7. The signed APK will be in `app/build/outputs/apk/release/app-release.apk`

## Database Schema

### Users Table
- `id` (Primary Key)
- `email` (Unique)
- `password`
- `name`
- `registrationNo`
- `department`
- `hall`
- `phone`
- `role` (student/admin)

### Meal Records Table
- `id` (Primary Key)
- `userId` (Foreign Key)
- `mealType` (breakfast/lunch/dinner)
- `date` (timestamp)
- `month` (YYYY-MM format)

### App Settings Table
- `id` (Primary Key, always 1)
- `mealRate` (cost per meal)
- `monthlyMealLimit`
- `breakfastStartHour`, `breakfastEndHour`
- `lunchStartHour`, `lunchEndHour`
- `dinnerStartHour`, `dinnerEndHour`

## Usage Guide

### For Students

1. **Registration**
   - Open the app
   - Click "Register"
   - Fill in all required information
   - Click "Register" button

2. **Login**
   - Enter email and password
   - Select "Student Login" radio button
   - Click "Login"

3. **Mark Meal**
   - On the dashboard, click the meal button (Breakfast/Lunch/Dinner)
   - Meal can only be marked during valid time windows
   - View meal count and remaining meals on dashboard

4. **View Profile**
   - Click menu (three dots) → "Profile"
   - View your personal information

5. **View Meal History**
   - Click menu → "Meal History"
   - See all your past meal records

6. **View Meal Schedule**
   - Click menu → "Meal Schedule"
   - See meal time windows

### For Admin

1. **Login**
   - Enter admin email and password
   - Select "Admin Login" radio button
   - Click "Login"

2. **View Students**
   - Click "View Students" on dashboard
   - See list of all registered students

3. **View Meal Reports**
   - Click "Meal Reports" on dashboard
   - See monthly meal reports with costs per student

4. **Update Settings**
   - Click "Settings" on dashboard
   - Update meal rate, monthly limit, and time windows
   - Click "Save"

## Key Features Implementation

### Time Window Validation
- Students can only mark meals during predefined time windows
- Time windows are set by admin in settings
- Validation happens in real-time when marking meals

### Monthly Meal Limit
- Admin sets monthly meal limit in settings
- Students cannot exceed this limit
- Meal count resets automatically each month

### Cost Calculation
- Admin sets meal rate (cost per meal)
- System calculates total cost per student per month
- Reports show meal count and total cost

## Troubleshooting

### Build Errors
- **Gradle sync failed**: Check internet connection, sync again
- **SDK not found**: Install required SDK versions in SDK Manager
- **Dependency errors**: Invalidate caches and restart (File → Invalidate Caches)

### Runtime Errors
- **App crashes on launch**: Check logcat for error messages
- **Database errors**: Clear app data and reinstall
- **Login issues**: Verify credentials, check database initialization

### Common Issues
- **Meal marking not working**: Check if current time is within meal time window
- **Meal limit exceeded**: Wait for next month or admin can increase limit
- **Admin login fails**: Use default credentials

## Development Notes

- The app uses Room database with main thread queries for simplicity
- In production, consider using background threads for database operations
- Password storage is plain text (for demo purposes)
- Consider implementing password hashing for production use
- Monthly reset logic should be implemented with a background service or alarm

## License

This project is created for educational purposes.

## Support

For issues or questions, please check the code comments or refer to Android documentation.

---

**Built with ❤️ for SUST Shah Paran Hall**

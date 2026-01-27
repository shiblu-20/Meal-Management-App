# Project Structure

## Complete File List

### Root Files
- `build.gradle` - Project-level build configuration
- `settings.gradle` - Project settings
- `gradle.properties` - Gradle properties
- `.gitignore` - Git ignore rules
- `README.md` - Project documentation

### App Module (`app/`)

#### Build Configuration
- `app/build.gradle` - App-level build configuration and dependencies
- `app/proguard-rules.pro` - ProGuard rules

#### Manifest
- `app/src/main/AndroidManifest.xml` - Application manifest with all activities

#### Java Source Files (`app/src/main/java/com/sust/mealmanagement/`)

**Data Layer:**
- `data/entities/User.java` - User entity (Student/Admin)
- `data/entities/MealRecord.java` - Meal record entity
- `data/entities/AppSettings.java` - Application settings entity
- `data/dao/UserDao.java` - User data access object
- `data/dao/MealRecordDao.java` - Meal record data access object
- `data/dao/AppSettingsDao.java` - Settings data access object
- `data/database/AppDatabase.java` - Room database class

**Repository Layer:**
- `repository/UserRepository.java` - User repository
- `repository/MealRepository.java` - Meal repository
- `repository/SettingsRepository.java` - Settings repository

**ViewModel Layer:**
- `viewmodel/LoginViewModel.java` - Login ViewModel
- `viewmodel/RegisterViewModel.java` - Registration ViewModel
- `viewmodel/StudentDashboardViewModel.java` - Student dashboard ViewModel
- `viewmodel/AdminDashboardViewModel.java` - Admin dashboard ViewModel

**UI Layer - Activities:**
- `ui/activities/SplashActivity.java` - Splash screen
- `ui/activities/LoginActivity.java` - Login screen
- `ui/activities/RegisterActivity.java` - Registration screen
- `ui/activities/StudentDashboardActivity.java` - Student dashboard
- `ui/activities/AdminDashboardActivity.java` - Admin dashboard
- `ui/activities/ProfileActivity.java` - Student profile
- `ui/activities/MealHistoryActivity.java` - Meal history list
- `ui/activities/MealScheduleActivity.java` - Meal schedule view
- `ui/activities/AdminSettingsActivity.java` - Admin settings
- `ui/activities/StudentListActivity.java` - Student list (admin)
- `ui/activities/MealReportActivity.java` - Meal reports (admin)

**UI Layer - Adapters:**
- `ui/adapters/MealHistoryAdapter.java` - Meal history RecyclerView adapter
- `ui/adapters/StudentListAdapter.java` - Student list RecyclerView adapter
- `ui/adapters/MealReportAdapter.java` - Meal report RecyclerView adapter

**Utilities:**
- `utils/SessionManager.java` - SharedPreferences session management
- `utils/DateUtils.java` - Date and time utilities
- `utils/InputValidator.java` - Input validation utilities
- `utils/DatabaseInitializer.java` - Database initialization (default admin)

#### Resources (`app/src/main/res/`)

**Layouts (`layout/`):**
- `activity_splash.xml` - Splash screen layout
- `activity_login.xml` - Login screen layout
- `activity_register.xml` - Registration screen layout
- `activity_student_dashboard.xml` - Student dashboard layout
- `activity_admin_dashboard.xml` - Admin dashboard layout
- `activity_profile.xml` - Profile screen layout
- `activity_meal_history.xml` - Meal history screen layout
- `activity_meal_schedule.xml` - Meal schedule screen layout
- `activity_admin_settings.xml` - Admin settings screen layout
- `activity_student_list.xml` - Student list screen layout
- `activity_meal_report.xml` - Meal report screen layout
- `item_meal_history.xml` - Meal history item layout
- `item_student.xml` - Student item layout
- `item_meal_report.xml` - Meal report item layout

**Menus (`menu/`):**
- `student_menu.xml` - Student options menu
- `admin_menu.xml` - Admin options menu

**Values (`values/`):**
- `strings.xml` - String resources
- `colors.xml` - Color resources
- `themes.xml` - Theme resources

## Database Schema

### Users Table
- Stores student and admin user information
- Fields: id, email, password, name, registrationNo, department, hall, phone, role

### Meal Records Table
- Stores meal records for students
- Fields: id, userId, mealType, date, month
- Foreign key relationship with Users table

### App Settings Table
- Stores application-wide settings
- Fields: id, mealRate, monthlyMealLimit, meal time windows
- Only one record (id = 1)

## Architecture Flow

1. **UI Layer (Activities)**
   - User interactions trigger ViewModel methods
   - Observe LiveData from ViewModels for updates

2. **ViewModel Layer**
   - Contains business logic
   - Communicates with Repository layer
   - Exposes LiveData for UI observation

3. **Repository Layer**
   - Abstracts data sources
   - Handles database operations
   - Returns data to ViewModels

4. **Data Layer**
   - Room database entities
   - DAOs for database queries
   - Database instance management

## Key Features Implementation

### Authentication
- Local authentication using email and password
- Session management with SharedPreferences
- Role-based access (student/admin)

### Meal Management
- Time window validation for meal marking
- Monthly meal limit enforcement
- Automatic meal count tracking
- Meal history tracking

### Admin Features
- Settings management (meal rate, limits, time windows)
- Student list viewing
- Monthly meal reports with cost calculations

## Dependencies

- AndroidX AppCompat
- Material Design Components
- Room Database
- Lifecycle Components (ViewModel, LiveData)
- RecyclerView and CardView
- ConstraintLayout

## Build Configuration

- **Min SDK**: 24 (Android 7.0)
- **Target SDK**: 34 (Android 14)
- **Compile SDK**: 34
- **Java Version**: 8
- **Build Tools**: Gradle 8.1.0

lib/
├── main.dart                     # Entry point (Setup RiverpodScope here)
├── app.dart                      # MaterialApp, Theme, Router config
├── core/                         # GLOBAL STUFF (Used everywhere)
│   ├── constants/
│   │   ├── api_endpoints.dart    # "https://api.dlab.com/..."
│   │   └── app_assets.dart       # "assets/images/logo.png"
│   ├── theme/
│   │   ├── app_theme.dart        # Light/Dark mode logic
│   │   ├── app_colors.dart       # D.LAB Brand Colors
│   │   └── app_text_styles.dart  # Font styles (Google Fonts)
│   ├── utils/
│   │   ├── validators.dart       # Email/Phone regex
│   │   └── date_formatter.dart   # "12 Feb 2026" logic
│   ├── network/
│   │   ├── dio_client.dart       # Dio setup with Interceptors
│   │   └── api_exception.dart    # Error handling
│   ├── router/
│   │   └── app_router.dart       # GoRouter configuration
│   └── common_widgets/           # Reusable UI (Buttons, TextFields)
│       ├── primary_button.dart
│       └── custom_textfield.dart
│
├── features/                     # ACTUAL APP FEATURES
│   ├── onboarding/               # Splash & Intro Slides
│   │   ├── data/                 # Static data for slides
│   │   ├── presentation/
│   │   │   ├── splash_screen.dart
│   │   │   └── onboarding_screen.dart
│   │   └── providers/            # Logic (Has user seen intro?)
│   │
│   ├── auth/                     # Login, OTP, Signup
│   │   ├── data/                 # Auth Repository (API calls)
│   │   ├── domain/               # User Model
│   │   ├── presentation/         # LoginScreen, OtpScreen
│   │   └── providers/            # AuthStateNotifier
│   │
│   ├── dashboard/                # The Bottom Navigation Shell
│   │   ├── presentation/
│   │   │   └── dashboard_screen.dart # Scaffhold with BottomNavBar
│   │   └── providers/            # BottomNavIndexProvider
│   │
│   ├── home/                     # Home Tab
│   │   ├── presentation/
│   │   │   ├── home_screen.dart
│   │   │   └── widgets/          # Home-specific widgets (Banners)
│   │   └── providers/
│   │
│   ├── products/                 # Listing, Detail, Search
│   │   ├── data/
│   │   ├── domain/               # Product Model
│   │   ├── presentation/
│   │   └── providers/
│   │
│   └── cart/                     # Cart & Checkout
│       └── ...
│
└── main_production.dart          # specific config for prod
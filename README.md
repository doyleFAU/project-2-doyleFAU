Doyle Bradford, Z23673509

![Simulator Screen Recording - iPhone 16 Pro - 2025-09-14 at 03 07 41](https://github.com/user-attachments/assets/bac084e6-45c0-4936-9a1d-0989c9a0e71c)

# 📸 Lab Insta Parse - Instagram Data Parser

A modern iOS application built with Swift that parses and displays Instagram data, providing users with insights into their social media activity and content analysis.

## 📱 App Overview

**Lab Insta Parse** is a powerful iOS application designed to parse, analyze, and visualize Instagram data. The app provides users with detailed insights into their Instagram activity, including post analytics, engagement metrics, and content categorization.

## ✨ Key Features

- **This app allows tou to sign im and sign up with a username, email and password
- **Another feature is that it allows the user to create a post by choosing an image and text to go with it
- **After that, you can then see your own post along with other users posts

### 📊 Data Parsing & Analysis
- **Instagram Data Import**: Parse Instagram data exports and JSON files
- **Content Analysis**: Analyze posts, stories, and media content
- **Engagement Metrics**: Track likes, comments, and interaction patterns
- **Hashtag Analysis**: Extract and analyze hashtag usage patterns
- **Media Processing**: Handle photos and videos from Instagram exports

### 📈 Analytics & Insights
- **Post Statistics**: View detailed metrics for individual posts
- **Engagement Trends**: Track engagement over time
- **Content Categories**: Automatically categorize content types
- **Performance Metrics**: Analyze reach, impressions, and engagement rates
- **Export Reports**: Generate and share analytics reports

### 🎨 User Interface
- **Modern Design**: Clean, intuitive interface following iOS design guidelines
- **Interactive Charts**: Visualize data with interactive graphs and charts
- **Photo Grid**: Browse Instagram content in an organized grid layout
- **Search & Filter**: Find specific posts or content types quickly
- **Dark Mode**: Full support for iOS dark mode

### 🔒 Privacy & Security
- **Local Processing**: All data processing happens on-device
- **No Cloud Storage**: Data never leaves your device
- **Secure Parsing**: Safe handling of Instagram data exports
- **Privacy First**: No data collection or tracking

## 🏗️ Architecture & Technology

### **Framework & Language**
- **iOS**: Native iOS application
- **Language**: Swift 5.0+
- **UI Framework**: UIKit with programmatic UI
- **Minimum iOS Version**: iOS 14.0+
- **Deployment Target**: iOS 16.0+

### **Core Components**
- **Data Parser**: JSON parsing and data extraction
- **Analytics Engine**: Data analysis and metric calculation
- **UI Controllers**: View controllers for different app sections
- **Data Models**: Structured data representation
- **Utility Classes**: Helper functions and extensions

### **Key Classes**
- `InstagramDataParser`: Handles JSON parsing and data extraction
- `AnalyticsViewController`: Main analytics dashboard
- `PostDetailViewController`: Detailed post view
- `MediaGridViewController`: Photo and video grid display
- `DataExportManager`: Handles data export functionality
- `AnalyticsEngine`: Core analytics calculations

### **Data Models**
- `InstagramPost`: Individual post data structure
- `InstagramUser`: User profile information
- `EngagementMetrics`: Likes, comments, and interaction data
- `AnalyticsData`: Aggregated analytics information

## 🚀 Getting Started

### **Prerequisites**
- macOS with Xcode 14.0 or later
- iOS Simulator or physical iOS device (iOS 14.0+)
- Basic knowledge of Swift and iOS development
- Instagram data export (JSON format)

### **Installation Steps**

1. **Clone the Repository**
   ```bash
   git clone https://github.com/your-username/lab-insta-parse.git
   cd lab-insta-parse
   ```

2. **Open in Xcode**
   - Double-click `lab-insta-parse.xcodeproj`
   - Or open Xcode and select "Open a project or file"

3. **Configure Project**
   - Select your development team in project settings
   - Choose target device or simulator
   - Ensure bundle identifier is unique

4. **Build and Run**
   - Press `⌘ + R` or click the Run button (▶️)
   - The app will launch in the simulator or on your device

### **First Launch**
- The app will guide you through importing Instagram data
- You can use sample data for testing
- Explore the analytics dashboard to see parsed data

## 📱 App Usage

### **Importing Instagram Data**
1. Tap "Import Data" on the main screen
2. Select your Instagram data export file
3. Wait for parsing to complete
4. View your data in the analytics dashboard

### **Viewing Analytics**
- **Overview**: General statistics and trends
- **Posts**: Individual post analysis
- **Engagement**: Like and comment patterns
- **Hashtags**: Hashtag usage analysis
- **Media**: Photo and video content

### **Exploring Content**
- **Grid View**: Browse all posts in a grid
- **List View**: Detailed list with metrics
- **Search**: Find specific posts or content
- **Filter**: Filter by date, engagement, or content type

### **Exporting Data**
- **Reports**: Generate PDF reports
- **CSV Export**: Export data for external analysis
- **Share**: Share insights with others

## 🔧 Technical Implementation

### **Data Parsing**
- **JSON Processing**: Efficient parsing of Instagram data exports
- **Error Handling**: Robust error handling for malformed data
- **Memory Management**: Efficient handling of large datasets
- **Background Processing**: Non-blocking data processing

### **Analytics Engine**
- **Metric Calculation**: Real-time analytics computation
- **Data Aggregation**: Efficient data summarization
- **Trend Analysis**: Pattern recognition and trend detection
- **Performance Optimization**: Fast processing of large datasets

### **UI Implementation**
- **Programmatic UI**: Dynamic interface creation
- **Auto Layout**: Responsive design for all device sizes
- **Custom Views**: Specialized views for data visualization
- **Animation**: Smooth transitions and interactions

### **Data Management**
- **Core Data**: Local data persistence
- **Memory Optimization**: Efficient memory usage
- **Caching**: Smart caching for improved performance
- **Background Tasks**: Background data processing

## 📊 Supported Data Types

### **Instagram Export Data**
- **Posts**: Individual post information
- **Stories**: Story content and metadata
- **Media**: Photos and videos
- **Comments**: Comment data and engagement
- **Likes**: Like information and timestamps
- **Profile**: User profile information

### **Analytics Metrics**
- **Engagement Rate**: Likes and comments per post
- **Posting Frequency**: Posts per day/week/month
- **Hashtag Performance**: Most effective hashtags
- **Content Analysis**: Photo vs video performance
- **Time Analysis**: Best posting times

## 🎨 UI/UX Features

### **Visual Design**
- **System Colors**: Native iOS color scheme
- **Typography**: Dynamic type support
- **Icons**: SF Symbols for consistency
- **Layout**: Adaptive layout for all devices

### **Interactions**
- **Smooth Animations**: Fluid transitions
- **Haptic Feedback**: Tactile response
- **Gesture Support**: Swipe and tap gestures
- **Accessibility**: VoiceOver and accessibility support

### **Data Visualization**
- **Charts**: Interactive charts and graphs
- **Grid Layout**: Organized content display
- **Filtering**: Dynamic content filtering
- **Search**: Real-time search functionality

## 🔒 Privacy & Security

### **Data Protection**
- **Local Storage**: All data stored locally
- **No Network**: No data transmission
- **Secure Parsing**: Safe data processing
- **User Control**: Full control over data

### **Permissions**
- **File Access**: Only for importing data
- **No Camera**: No camera access required
- **No Location**: No location services
- **No Contacts**: No contact access

## 🛠️ Development

### **Project Structure**
```
lab-insta-parse/
├── Sources/
│   ├── Models/
│   ├── Views/
│   ├── Controllers/
│   ├── Services/
│   └── Utilities/
├── Resources/
│   ├── Assets.xcassets
│   └── Info.plist
└── Tests/
    ├── UnitTests/
    └── UITests/
```

### **Dependencies**
- **No External Dependencies**: Pure Swift implementation
- **System Frameworks**: Only iOS system frameworks
- **Core Data**: For local data persistence
- **Charts**: Native charting capabilities

### **Testing**
- **Unit Tests**: Comprehensive test coverage
- **UI Tests**: Automated UI testing
- **Performance Tests**: Memory and performance testing
- **Data Tests**: Data parsing validation

## 📝 Requirements

### **System Requirements**
- **iOS**: 14.0 or later
- **Xcode**: 14.0 or later
- **Swift**: 5.7 or later
- **Device**: iPhone or iPad

### **Data Requirements**
- **Instagram Export**: JSON format data export
- **File Size**: Up to 1GB supported
- **Format**: Standard Instagram data export format

## 🤝 Contributing

### **How to Contribute**
1. Fork the repository
2. Create a feature branch
3. Make your changes
4. Add tests for new functionality
5. Submit a pull request

### **Code Style**
- Follow Swift style guidelines
- Use meaningful variable names
- Add comments for complex logic
- Write comprehensive tests


## 👥 Authors

- **Doyle Bradford** - *Initial work* - [@doylebradford](https://github.com/doylebradford)

## 🙏 Acknowledgments

- Instagram for providing data export functionality
- Apple for excellent iOS development tools
- The Swift community for inspiration and support


## 🔄 Version History

### **Version 1.0.0**
- Initial release
- Basic Instagram data parsing
- Analytics dashboard
- Data export functionality

---

**Note**: This app is for educational and personal use only. It does not collect or transmit any data to external servers. All processing happens locally on your device.

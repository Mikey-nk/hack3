# EcoTracker - AI-Powered Carbon Footprint Estimator

A comprehensive React application that helps users track and reduce their carbon footprint using AI-powered insights and Firebase backend.

## Features

🌱 **AI-Powered Calculator**: Advanced algorithms analyze lifestyle data for accurate carbon footprint estimates
📊 **Progress Tracking**: Monitor environmental impact over time with detailed charts
🤖 **Personalized Insights**: AI-generated recommendations for reducing emissions
🏆 **Achievement System**: Earn badges for positive environmental changes
📱 **Responsive Design**: Works seamlessly across desktop and mobile devices
🔒 **Secure Authentication**: Firebase-powered user authentication and data storage

## Tech Stack

- **Frontend**: React 18, React Router, Recharts for data visualization
- **Backend**: Firebase (Authentication, Firestore, Analytics)
- **UI**: Custom CSS with modern design principles
- **Icons**: Lucide React
- **Charts**: Recharts library for data visualization

## Prerequisites

- Node.js (v14 or higher)
- npm or yarn
- Firebase account and project

## Installation

1. **Clone the repository**:
   ```bash
   git clone <repository-url>
   cd hack2
   ```

2. **Install dependencies**:
   ```bash
   npm install
   ```

3. **Set up Firebase**:
   - Create a new Firebase project at [Firebase Console](https://console.firebase.google.com/)
   - Enable Authentication (Email/Password)
   - Enable Firestore Database
   - Get your Firebase configuration object

4. **Configure Firebase**:
   - Open `src/firebase/config.js`
   - Replace the placeholder values with your Firebase configuration:
   ```javascript
   const firebaseConfig = {
     apiKey: "your-api-key",
     authDomain: "your-project.firebaseapp.com",
     projectId: "your-project-id",
     storageBucket: "your-project.appspot.com",
     messagingSenderId: "123456789",
     appId: "your-app-id",
     measurementId: "your-measurement-id"
   };
   ```

5. **Set up Firestore Rules**:
   ```javascript
   rules_version = '2';
   service cloud.firestore {
     match /databases/{database}/documents {
       match /carbonFootprints/{document} {
         allow read, write: if request.auth != null && request.auth.uid == resource.data.userId;
       }
     }
   }
   ```

## Running the Application

1. **Development server**:
   ```bash
   npm start
   ```
   The app will open at [http://localhost:3000](http://localhost:3000)

2. **Build for production**:
   ```bash
   npm run build
   ```

3. **Run tests**:
   ```bash
   npm test
   ```

## Project Structure

```
src/
├── components/          # Reusable components
│   ├── CarbonResult.js  # Results display component
│   └── Navbar.js        # Navigation component
├── contexts/            # React contexts
│   └── AuthContext.js   # Authentication context
├── firebase/            # Firebase configuration
│   └── config.js        # Firebase setup
├── pages/              # Page components
│   ├── Calculator.js   # Carbon footprint calculator
│   ├── Dashboard.js    # User dashboard with charts
│   ├── Home.js         # Landing page
│   ├── Login.js        # Login page
│   ├── Profile.js      # User profile
│   └── Register.js     # Registration page
├── services/           # API services
│   └── carbonService.js # Firestore operations
├── App.css            # Global styles
├── App.js             # Main application component
├── index.css          # Base styles
└── index.js           # Application entry point
```

## Key Features Explained

### AI-Powered Calculation
The calculator uses scientifically-backed emission factors for:
- **Transportation**: Car type-specific emissions, public transport, flights
- **Energy**: Electricity and gas usage with regional factors
- **Lifestyle**: Diet choices, shopping habits, recycling practices

### Real-time Insights
AI algorithms analyze user data to provide:
- Identification of highest emission sources
- Personalized reduction recommendations
- Progress tracking against global averages
- Achievement unlocking based on improvements

### Data Visualization
Interactive charts show:
- Carbon footprint trends over time
- Breakdown by emission categories
- Comparisons with targets and averages
- Achievement progress

## Firebase Security

The application implements proper security rules:
- Users can only access their own carbon footprint data
- Authentication required for all database operations
- Secure data validation on the client side

## Contributing

1. Fork the repository
2. Create a feature branch (`git checkout -b feature/AmazingFeature`)
3. Commit your changes (`git commit -m 'Add some AmazingFeature'`)
4. Push to the branch (`git push origin feature/AmazingFeature`)
5. Open a Pull Request

## Environment Variables

For production deployment, consider using environment variables:

```bash
REACT_APP_FIREBASE_API_KEY=your-api-key
REACT_APP_FIREBASE_AUTH_DOMAIN=your-auth-domain
REACT_APP_FIREBASE_PROJECT_ID=your-project-id
```

## Deployment

### Netlify/Vercel
1. Build the project: `npm run build`
2. Deploy the `build` folder

### Firebase Hosting
1. Install Firebase CLI: `npm install -g firebase-tools`
2. Login: `firebase login`
3. Initialize hosting: `firebase init hosting`
4. Deploy: `firebase deploy`

## Future Enhancements

- [ ] Social features for community challenges
- [ ] Integration with IoT devices for automatic tracking
- [ ] Carbon offset marketplace
- [ ] Mobile app version
- [ ] Multi-language support
- [ ] Advanced AI recommendations using machine learning

## License

This project is licensed under the MIT License - see the LICENSE file for details.

## Support

For support and questions, please open an issue in the GitHub repository or contact the development team.

---

**EcoTracker** - Making carbon footprint tracking accessible and actionable for everyone.

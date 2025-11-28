# Genetic Trait Predictor

## Overview

The Genetic Trait Predictor is a full-stack web application that predicts offspring genetic traits and disease probabilities based on parental information. The system provides trait predictions (eye color, hair color, blood type, height, weight) and calculates risk assessments for 8 genetic conditions. It also includes an expert consultation feature to connect users with genetic counselors and medical specialists.

The application serves as an educational and informational tool for understanding genetic inheritance patterns, using probability-based algorithms to simulate Mendelian genetics and disease risk factors.

## Project Status

**Status**: ✅ Complete and Fully Functional
**Last Updated**: October 8, 2025

The application is fully implemented with:
- ✅ React frontend with gradient UI and animations
- ✅ Flask backend with genetic prediction algorithms
- ✅ Full API communication working (Replit-compatible URL handling)
- ✅ All pages functional: Home, Prediction Form, Results, Consultancy
- ✅ Responsive design for desktop and mobile
- ✅ README documentation complete

## User Preferences

Preferred communication style: Simple, everyday language.

## System Architecture

### Frontend Architecture

**Framework Choice: React with Vite**
- **Problem**: Need for fast development environment with modern React features
- **Solution**: Vite provides instant HMR (Hot Module Replacement) and optimized builds
- **Rationale**: Vite offers significantly faster cold starts and updates compared to traditional bundlers like webpack

**Routing Strategy: React Router DOM**
- **Implementation**: Client-side routing for navigation between Home, Prediction Form, Results, and Consultancy pages
- **Benefits**: Enables SPA (Single Page Application) experience without full page reloads

**Styling Approach: TailwindCSS with Custom Animations**
- **Problem**: Need for rapid UI development with consistent design system
- **Solution**: Utility-first CSS framework with Framer Motion for animations
- **Advantages**: Reduces CSS bundle size, provides responsive design patterns out-of-box, and enables smooth UI transitions

**State Management**
- Component-level state using React hooks (no global state library currently implemented)
- Form data managed locally and passed to backend via API calls

**Development Server Configuration**
- Host: `0.0.0.0` (allows external access)
- Port: `5000` (frontend server)
- HMR protocol: WebSocket Secure (WSS) on port 443 for cloud environments
- Strict port enforcement enabled

### Backend Architecture

**Framework: Python Flask**
- **Problem**: Need lightweight API server for genetic prediction calculations
- **Solution**: Flask microframework with minimal overhead
- **Rationale**: Simple REST API requirements don't necessitate a full-featured framework like Django

**API Design Pattern: RESTful endpoints**
- `POST /predict` - Accepts parental genetic data, returns offspring predictions
- `GET /doctors` - Returns genetic specialist directory
- `GET /health` - Service health monitoring

**Prediction Algorithm Approach**
- **Current Implementation**: Probability-based calculations using NumPy
- **Genetic Models**: Simplified Mendelian inheritance patterns with weighted probabilities
- **Future Enhancement**: scikit-learn integration ready for ML-based predictions

**CORS Configuration**
- Flask-CORS enabled for cross-origin requests from frontend (port 5000 to port 8000)
- Essential for development environment where frontend and backend run on different ports

**Calculation Engine**
- NumPy arrays for probability distributions
- Weighted random selection based on genetic dominance patterns
- Separate prediction functions for each trait type (modular design)

### Data Flow

1. User inputs parental genetic information in React frontend
2. Axios HTTP client sends POST request to Flask backend
3. Backend calculates probabilities using genetic algorithms
4. Results returned as JSON and displayed with Framer Motion animations
5. No persistent storage - stateless request/response cycle

### Error Handling & Validation

- Frontend: Form validation before API submission
- Backend: Input sanitization and error responses
- No authentication layer currently implemented (open access)

## External Dependencies

### Frontend Dependencies

**Core Libraries**
- `react` (v19.1.1) & `react-dom` - UI framework
- `react-router-dom` (v7.9.3) - Client-side routing
- `axios` (v1.12.2) - HTTP client for API communication
- `framer-motion` (v12.23.22) - Animation library

**Styling**
- `tailwindcss` (v3.4.17) - Utility-first CSS framework
- `autoprefixer` (v10.4.21) - CSS vendor prefixing
- `postcss` (v8.5.6) - CSS transformation tool

**Development Tools**
- `vite` (v7.1.7) - Build tool and dev server
- `@vitejs/plugin-react` (v5.0.4) - React plugin for Vite
- `eslint` with React-specific plugins - Code quality

### Backend Dependencies

**Core Framework**
- `Flask` - Python web framework
- `flask-cors` - CORS handling middleware

**Scientific Computing**
- `numpy` - Numerical operations and probability calculations
- `scikit-learn` - ML library (imported but not actively used in current implementation)

### Infrastructure Requirements

**Port Allocation**
- Frontend: Port 5000
- Backend: Port 8000
- WebSocket HMR: Port 443 (for cloud deployments)

**Runtime Environment**
- Node.js environment for frontend build
- Python 3.x runtime for backend
- No database currently required (stateless architecture)

**Build Pipeline**
- Vite build process for production frontend
- No containerization configured (can be added)

### Third-Party Services

**Currently Integrated**: None

**Potential Integrations** (based on code structure):
- Medical specialist directory API (for `/doctors` endpoint)
- Genetic database APIs for improved prediction accuracy
- Authentication providers (Auth0, Firebase) for user management
- Analytics services for usage tracking
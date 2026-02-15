# Design Document: AI-Powered Agricultural Platform

## Overview

The AI-powered agricultural platform is a mobile-responsive web application designed to serve Indian rural farmers by providing AI-driven crop management guidance and direct market access. The platform addresses two critical challenges: (1) lack of expert agricultural advice and crop disease management, and (2) exploitation by middlemen and lack of market price transparency.

The system architecture follows a modern web application pattern with a React-based frontend, Node.js/Express backend, PostgreSQL database, and integration with AI/ML services for crop recommendations and disease detection. The platform is designed for scalability, offline capability, and accessibility for users with varying digital literacy levels.

### Key Design Principles

1. **Mobile-First Design**: Optimized for smartphone access with responsive layouts
2. **Progressive Web App (PWA)**: Offline capability through service workers and local caching
3. **Multilingual Support**: i18n framework supporting 7 Indian languages
4. **Accessibility**: Simple UX with visual aids, large touch targets, and voice input support
5. **Scalability**: Microservices architecture for independent scaling of AI services
6. **Security**: End-to-end encryption, secure authentication, and data privacy compliance

## Architecture

### High-Level Architecture

```mermaid
graph TB
    subgraph "Client Layer"
        PWA[Progressive Web App<br/>React + PWA]
        Cache[Service Worker<br/>Offline Cache]
    end
    
    subgraph "API Gateway Layer"
        Gateway[API Gateway<br/>Rate Limiting, Auth]
    end
    
    subgraph "Application Layer"
        Auth[Auth Service<br/>JWT, Sessions]
        User[User Service<br/>Profiles, Preferences]
        Crop[Crop Service<br/>Profiles, Management]
        Market[Marketplace Service<br/>Listings, Transactions]
        Advisory[Advisory Service<br/>Guidance, Alerts]
    end
    
    subgraph "AI/ML Layer"
        Recommend[Recommendation Engine<br/>Crop Suggestions]
        Disease[Disease Detection<br/>Image Analysis]
        Price[Price Service<br/>Market Data]
    end
    
    subgraph "Data Layer"
        DB[(PostgreSQL<br/>User, Crop, Transaction Data)]
        Cache2[(Redis<br/>Sessions, Cache)]
        Storage[Object Storage<br/>Images]
    end
    
    subgraph "External Services"
        Weather[Weather API]
        Mandi[Mandi Price API]
        SMS[SMS Gateway]
    end
    
    PWA --> Cache
    PWA --> Gateway
    Gateway --> Auth
    Gateway --> User
    Gateway --> Crop
    Gateway --> Market
    Gateway --> Advisory
    
    Crop --> Recommend
    Crop --> Disease
    Market --> Price
    Advisory --> Weather
    
    Auth --> DB
    User --> DB
    Crop --> DB
    Market --> DB
    Advisory --> DB
    
    Auth --> Cache2
    Disease --> Storage
    
    Price --> Mandi
    Advisory --> Weather
    Auth --> SMS
```

### Technology Stack

**Frontend:**
- React 18 with TypeScript for type safety
- React Router for navigation
- React Query for server state management
- i18next for internationalization
- Workbox for PWA and offline support
- Tailwind CSS for responsive styling

**Backend:**
- Node.js 20 LTS with Express
- TypeScript for type safety
- JWT for authentication
- Prisma ORM for database access
- Bull for job queues (async processing)

**Database:**
- PostgreSQL 15 for relational data
- Redis for session storage and caching

**AI/ML Services:**
- TensorFlow.js or PyTorch for disease detection model
- Python FastAPI for ML model serving
- Pre-trained models: ResNet50 or EfficientNet for image classification

**Infrastructure:**
- Docker containers for services
- Kubernetes for orchestration (scalability)
- AWS S3 or equivalent for image storage
- CloudFront or CDN for static asset delivery

## Components and Interfaces

### 1. Authentication Service

**Responsibilities:**
- User registration and phone verification
- JWT token generation and validation
- Session management
- Role-based access control

**Key Interfaces:**

```typescript
interface AuthService {
  // Register new user with phone verification
  register(userData: UserRegistration): Promise<VerificationResult>
  
  // Verify phone with OTP code
  verifyPhone(phone: string, code: string): Promise<AuthToken>
  
  // Login with phone and OTP
  login(phone: string, code: string): Promise<AuthToken>
  
  // Validate JWT token
  validateToken(token: string): Promise<TokenPayload>
  
  // Refresh expired token
  refreshToken(refreshToken: string): Promise<AuthToken>
  
  // Logout and invalidate session
  logout(token: string): Promise<void>
}

interface UserRegistration {
  name: string
  phone: string
  role: 'farmer' | 'buyer'
  location: Location
  language: SupportedLanguage
}

interface AuthToken {
  accessToken: string
  refreshToken: string
  expiresIn: number
  userId: string
}

interface Location {
  state: string
  district: string
  village?: string
  pincode: string
}

type SupportedLanguage = 'en' | 'hi' | 'ta' | 'te' | 'mr' | 'bn' | 'gu'
```

### 2. User Service

**Responsibilities:**
- User profile management
- Language preference handling
- User settings and preferences

**Key Interfaces:**

```typescript
interface UserService {
  // Get user profile
  getProfile(userId: string): Promise<UserProfile>
  
  // Update user profile
  updateProfile(userId: string, updates: Partial<UserProfile>): Promise<UserProfile>
  
  // Update language preference
  setLanguage(userId: string, language: SupportedLanguage): Promise<void>
  
  // Delete user account
  deleteAccount(userId: string): Promise<void>
}

interface UserProfile {
  id: string
  name: string
  phone: string
  role: 'farmer' | 'buyer'
  location: Location
  language: SupportedLanguage
  createdAt: Date
  rating?: number
  transactionCount?: number
}
```

### 3. Crop Service

**Responsibilities:**
- Crop profile CRUD operations
- Crop growth stage tracking
- Integration with recommendation and disease detection services

**Key Interfaces:**

```typescript
interface CropService {
  // Create new crop profile
  createCropProfile(farmerId: string, cropData: CropProfileInput): Promise<CropProfile>
  
  // Update crop profile
  updateCropProfile(profileId: string, updates: Partial<CropProfileInput>): Promise<CropProfile>
  
  // Get crop profiles for farmer
  getCropProfiles(farmerId: string, filters?: CropFilters): Promise<CropProfile[]>
  
  // Mark crop as harvested
  harvestCrop(profileId: string, yieldData: YieldData): Promise<CropProfile>
  
  // Get crop recommendations
  getRecommendations(farmerId: string, criteria: RecommendationCriteria): Promise<CropRecommendation[]>
  
  // Detect disease from image
  detectDisease(profileId: string, image: ImageUpload): Promise<DiseaseDetectionResult>
}

interface CropProfileInput {
  cropType: string
  variety?: string
  plantingDate: Date
  area: number // in acres
  soilType: SoilType
  irrigationMethod: IrrigationType
  expectedHarvestDate?: Date
}

interface CropProfile extends CropProfileInput {
  id: string
  farmerId: string
  status: 'active' | 'harvested' | 'archived'
  currentStage: GrowthStage
  createdAt: Date
  updatedAt: Date
}

type SoilType = 'clay' | 'sandy' | 'loamy' | 'black' | 'red' | 'alluvial'
type IrrigationType = 'rainfed' | 'drip' | 'sprinkler' | 'flood' | 'canal'
type GrowthStage = 'germination' | 'vegetative' | 'flowering' | 'fruiting' | 'maturity'

interface YieldData {
  actualYield: number // in quintals
  quality: 'premium' | 'standard' | 'below-standard'
  notes?: string
}

interface RecommendationCriteria {
  location: Location
  soilType?: SoilType
  irrigationAvailable: boolean
  season: 'kharif' | 'rabi' | 'zaid'
  soilTestData?: SoilTestData
}

interface SoilTestData {
  pH: number
  nitrogen: number
  phosphorus: number
  potassium: number
  organicCarbon: number
}

interface CropRecommendation {
  cropType: string
  variety: string
  successProbability: number // 0-1
  expectedYield: YieldRange
  plantingWindow: DateRange
  waterRequirement: 'low' | 'medium' | 'high'
  marketDemand: 'low' | 'medium' | 'high'
  reasoning: string
}

interface YieldRange {
  min: number
  max: number
  unit: string
}

interface DateRange {
  start: Date
  end: Date
}

interface ImageUpload {
  data: Buffer | Blob
  mimeType: string
  size: number
}

interface DiseaseDetectionResult {
  detected: boolean
  confidence: number // 0-1
  disease?: DiseaseInfo
  recommendations: string[]
  timestamp: Date
}

interface DiseaseInfo {
  name: string
  scientificName?: string
  severity: 'low' | 'medium' | 'high' | 'critical'
  affectedArea?: number // percentage
  symptoms: string[]
  treatment: TreatmentInfo
}

interface TreatmentInfo {
  organic: string[]
  chemical: string[]
  preventive: string[]
  estimatedCost?: number
}
```

### 4. Marketplace Service

**Responsibilities:**
- Listing management (create, update, search)
- Transaction recording
- Buyer-farmer matching
- Rating and feedback system

**Key Interfaces:**

```typescript
interface MarketplaceService {
  // Create new listing
  createListing(farmerId: string, listingData: ListingInput): Promise<Listing>
  
  // Update listing
  updateListing(listingId: string, updates: Partial<ListingInput>): Promise<Listing>
  
  // Search listings
  searchListings(criteria: SearchCriteria): Promise<ListingSearchResult>
  
  // Express interest in listing
  expressInterest(buyerId: string, listingId: string, message?: string): Promise<Interest>
  
  // Complete transaction
  completeTransaction(listingId: string, transactionData: TransactionInput): Promise<Transaction>
  
  // Submit rating and feedback
  submitFeedback(transactionId: string, userId: string, feedback: FeedbackInput): Promise<Feedback>
  
  // Get user ratings
  getUserRating(userId: string): Promise<UserRating>
}

interface ListingInput {
  cropType: string
  variety?: string
  quantity: number
  unit: 'kg' | 'quintal' | 'ton'
  pricePerUnit: number
  qualityGrade: 'premium' | 'standard' | 'commercial'
  availableFrom: Date
  location: Location
  description?: string
  images?: string[] // URLs
}

interface Listing extends ListingInput {
  id: string
  farmerId: string
  status: 'available' | 'pending' | 'sold' | 'expired'
  createdAt: Date
  updatedAt: Date
  viewCount: number
  interestCount: number
}

interface SearchCriteria {
  cropType?: string
  location?: Location
  radius?: number // km
  minPrice?: number
  maxPrice?: number
  qualityGrade?: string[]
  availableFrom?: Date
  sortBy?: 'price' | 'distance' | 'rating' | 'date'
  page: number
  limit: number
}

interface ListingSearchResult {
  listings: Listing[]
  total: number
  page: number
  hasMore: boolean
}

interface Interest {
  id: string
  buyerId: string
  listingId: string
  message?: string
  status: 'pending' | 'accepted' | 'rejected'
  createdAt: Date
}

interface TransactionInput {
  buyerId: string
  quantity: number
  agreedPrice: number
  deliveryDate?: Date
  paymentMethod: 'cash' | 'upi' | 'bank-transfer'
}

interface Transaction extends TransactionInput {
  id: string
  listingId: string
  farmerId: string
  status: 'completed' | 'cancelled'
  completedAt: Date
  totalAmount: number
}

interface FeedbackInput {
  rating: number // 1-5
  comment?: string
  categories?: {
    quality: number
    communication: number
    timeliness: number
  }
}

interface Feedback extends FeedbackInput {
  id: string
  transactionId: string
  fromUserId: string
  toUserId: string
  createdAt: Date
}

interface UserRating {
  userId: string
  averageRating: number
  totalRatings: number
  categoryRatings: {
    quality: number
    communication: number
    timeliness: number
  }
}
```

### 5. Advisory Service

**Responsibilities:**
- Generate stage-specific farming advisories
- Weather-based alerts
- Weekly summary generation
- Integration with weather APIs

**Key Interfaces:**

```typescript
interface AdvisoryService {
  // Generate advisory for crop profile
  generateAdvisory(profileId: string): Promise<Advisory>
  
  // Get advisories for farmer
  getAdvisories(farmerId: string, filters?: AdvisoryFilters): Promise<Advisory[]>
  
  // Send weather alerts
  sendWeatherAlert(location: Location, alert: WeatherAlert): Promise<void>
  
  // Generate weekly summary
  generateWeeklySummary(farmerId: string): Promise<WeeklySummary>
  
  // Get specific guidance
  getGuidance(topic: GuidanceTopic, context: GuidanceContext): Promise<GuidanceContent>
}

interface Advisory {
  id: string
  farmerId: string
  cropProfileId: string
  type: 'stage-based' | 'weather-alert' | 'pest-alert' | 'market-update'
  title: string
  content: string
  priority: 'low' | 'medium' | 'high' | 'urgent'
  actionItems: ActionItem[]
  createdAt: Date
  expiresAt?: Date
  acknowledged: boolean
}

interface ActionItem {
  task: string
  deadline?: Date
  completed: boolean
}

interface WeatherAlert {
  type: 'heavy-rain' | 'drought' | 'extreme-heat' | 'frost' | 'storm'
  severity: 'low' | 'medium' | 'high'
  startDate: Date
  endDate: Date
  description: string
  recommendations: string[]
}

interface WeeklySummary {
  farmerId: string
  weekStart: Date
  weekEnd: Date
  upcomingTasks: ActionItem[]
  weatherOutlook: string
  marketTrends: MarketTrend[]
  alerts: Advisory[]
}

interface MarketTrend {
  cropType: string
  priceChange: number // percentage
  trend: 'rising' | 'falling' | 'stable'
  recommendation: string
}

type GuidanceTopic = 'irrigation' | 'fertilization' | 'pest-management' | 'harvesting' | 'post-harvest'

interface GuidanceContext {
  cropType: string
  growthStage: GrowthStage
  location: Location
  specificIssue?: string
}

interface GuidanceContent {
  topic: GuidanceTopic
  title: string
  content: string
  steps: string[]
  visualAids: string[] // URLs to images/videos
  estimatedCost?: number
  estimatedTime?: string
}
```

### 6. Market Price Service

**Responsibilities:**
- Fetch and aggregate market prices from multiple sources
- Calculate price trends
- Send price alerts

**Key Interfaces:**

```typescript
interface MarketPriceService {
  // Get current prices for crop
  getCurrentPrices(cropType: string, location: Location): Promise<PriceInfo>
  
  // Get price trends
  getPriceTrends(cropType: string, location: Location, period: number): Promise<PriceTrend>
  
  // Subscribe to price alerts
  subscribeToPriceAlerts(farmerId: string, cropTypes: string[]): Promise<void>
  
  // Update prices from external sources
  updatePrices(): Promise<void>
}

interface PriceInfo {
  cropType: string
  location: Location
  prices: {
    source: 'mandi' | 'wholesale' | 'platform' | 'retail'
    min: number
    max: number
    average: number
    unit: string
  }[]
  lastUpdated: Date
}

interface PriceTrend {
  cropType: string
  location: Location
  period: number // days
  dataPoints: PriceDataPoint[]
  trend: 'rising' | 'falling' | 'stable'
  changePercentage: number
}

interface PriceDataPoint {
  date: Date
  price: number
  volume?: number
}
```

### 7. Disease Detection Service (AI/ML)

**Responsibilities:**
- Image preprocessing and validation
- Disease classification using trained models
- Confidence scoring
- Treatment recommendation lookup

**Key Interfaces:**

```typescript
interface DiseaseDetectionService {
  // Analyze crop image for diseases
  analyzeImage(image: ImageUpload, cropType: string): Promise<DiseaseDetectionResult>
  
  // Get disease information
  getDiseaseInfo(diseaseName: string): Promise<DiseaseInfo>
  
  // Validate image quality
  validateImage(image: ImageUpload): Promise<ImageValidation>
}

interface ImageValidation {
  valid: boolean
  issues: string[]
  quality: 'poor' | 'acceptable' | 'good' | 'excellent'
}
```

### 8. Recommendation Engine (AI/ML)

**Responsibilities:**
- Analyze historical yield data
- Consider climate patterns and soil conditions
- Generate ranked crop recommendations
- Provide reasoning for recommendations

**Key Interfaces:**

```typescript
interface RecommendationEngine {
  // Generate crop recommendations
  recommend(criteria: RecommendationCriteria): Promise<CropRecommendation[]>
  
  // Get historical yield data
  getHistoricalYields(cropType: string, location: Location): Promise<YieldHistory>
  
  // Update recommendation model
  updateModel(trainingData: TrainingData): Promise<void>
}

interface YieldHistory {
  cropType: string
  location: Location
  years: YearlyYield[]
  average: number
}

interface YearlyYield {
  year: number
  yield: number
  weather: WeatherSummary
}

interface WeatherSummary {
  rainfall: number
  avgTemperature: number
  extremeEvents: string[]
}
```

## Data Models

### Database Schema

```typescript
// User table
interface UserModel {
  id: string // UUID
  name: string
  phone: string // unique, indexed
  phoneVerified: boolean
  role: 'farmer' | 'buyer'
  location: Location // JSONB
  language: SupportedLanguage
  createdAt: Date
  updatedAt: Date
  lastLoginAt: Date
  isActive: boolean
}

// CropProfile table
interface CropProfileModel {
  id: string // UUID
  farmerId: string // FK to User
  cropType: string // indexed
  variety: string
  plantingDate: Date
  area: number
  soilType: SoilType
  irrigationMethod: IrrigationType
  expectedHarvestDate: Date
  actualHarvestDate: Date
  status: 'active' | 'harvested' | 'archived'
  currentStage: GrowthStage
  yieldData: YieldData // JSONB
  createdAt: Date
  updatedAt: Date
}

// Listing table
interface ListingModel {
  id: string // UUID
  farmerId: string // FK to User
  cropType: string // indexed
  variety: string
  quantity: number
  unit: string
  pricePerUnit: number
  qualityGrade: string
  availableFrom: Date
  location: Location // JSONB
  description: string
  images: string[] // array
  status: 'available' | 'pending' | 'sold' | 'expired'
  viewCount: number
  interestCount: number
  createdAt: Date
  updatedAt: Date
}

// Transaction table
interface TransactionModel {
  id: string // UUID
  listingId: string // FK to Listing
  farmerId: string // FK to User
  buyerId: string // FK to User
  quantity: number
  agreedPrice: number
  totalAmount: number
  deliveryDate: Date
  paymentMethod: string
  status: 'completed' | 'cancelled'
  completedAt: Date
  createdAt: Date
}

// Advisory table
interface AdvisoryModel {
  id: string // UUID
  farmerId: string // FK to User, indexed
  cropProfileId: string // FK to CropProfile
  type: string
  title: string
  content: string // text
  priority: string
  actionItems: ActionItem[] // JSONB
  acknowledged: boolean
  createdAt: Date // indexed
  expiresAt: Date
}

// DiseaseDetection table
interface DiseaseDetectionModel {
  id: string // UUID
  cropProfileId: string // FK to CropProfile
  imageUrl: string
  detected: boolean
  confidence: number
  diseaseInfo: DiseaseInfo // JSONB
  recommendations: string[] // array
  createdAt: Date
}

// Feedback table
interface FeedbackModel {
  id: string // UUID
  transactionId: string // FK to Transaction
  fromUserId: string // FK to User
  toUserId: string // FK to User, indexed
  rating: number
  comment: string
  categories: object // JSONB
  createdAt: Date
}

// MarketPrice table
interface MarketPriceModel {
  id: string // UUID
  cropType: string // indexed
  location: Location // JSONB, indexed
  source: string
  minPrice: number
  maxPrice: number
  avgPrice: number
  unit: string
  date: Date // indexed
  createdAt: Date
}

// Interest table
interface InterestModel {
  id: string // UUID
  buyerId: string // FK to User
  listingId: string // FK to Listing, indexed
  message: string
  status: 'pending' | 'accepted' | 'rejected'
  createdAt: Date
  updatedAt: Date
}
```

### Indexes

```sql
-- User indexes
CREATE INDEX idx_user_phone ON users(phone);
CREATE INDEX idx_user_role ON users(role);

-- CropProfile indexes
CREATE INDEX idx_crop_farmer ON crop_profiles(farmer_id);
CREATE INDEX idx_crop_type ON crop_profiles(crop_type);
CREATE INDEX idx_crop_status ON crop_profiles(status);

-- Listing indexes
CREATE INDEX idx_listing_farmer ON listings(farmer_id);
CREATE INDEX idx_listing_crop ON listings(crop_type);
CREATE INDEX idx_listing_status ON listings(status);
CREATE INDEX idx_listing_location ON listings USING GIN(location);

-- Transaction indexes
CREATE INDEX idx_transaction_farmer ON transactions(farmer_id);
CREATE INDEX idx_transaction_buyer ON transactions(buyer_id);
CREATE INDEX idx_transaction_listing ON transactions(listing_id);

-- Advisory indexes
CREATE INDEX idx_advisory_farmer ON advisories(farmer_id);
CREATE INDEX idx_advisory_created ON advisories(created_at DESC);

-- Feedback indexes
CREATE INDEX idx_feedback_to_user ON feedbacks(to_user_id);

-- MarketPrice indexes
CREATE INDEX idx_price_crop ON market_prices(crop_type);
CREATE INDEX idx_price_date ON market_prices(date DESC);
CREATE INDEX idx_price_location ON market_prices USING GIN(location);
```

## Correctness Properties

*A property is a characteristic or behavior that should hold true across all valid executions of a system—essentially, a formal statement about what the system should do. Properties serve as the bridge between human-readable specifications and machine-verifiable correctness guarantees.*


### Property 1: Authentication Flow Integrity
*For any* valid user registration data (name, phone, role, location), registering and then authenticating with the verification code should create a valid user session with the correct user data.
**Validates: Requirements 1.1, 1.2**

### Property 2: Protected Resource Access Control
*For any* protected endpoint, attempting to access it without a valid authentication token should result in a redirect to the login page or authentication error.
**Validates: Requirements 1.3**

### Property 3: Role-Based Access Control
*For any* user with role "farmer" or "buyer", they should only be able to access features appropriate to their role (farmers cannot access buyer-only features and vice versa).
**Validates: Requirements 1.4**

### Property 4: Language Preference Consistency
*For any* supported language selection, all UI text, advisories, and recommendations should be displayed in that language, and the preference should persist across sessions.
**Validates: Requirements 2.2, 2.3, 2.4**

### Property 5: Language Change Reactivity
*For any* language preference change, the interface should update immediately without requiring a page reload.
**Validates: Requirements 2.5**

### Property 6: Crop Profile Persistence
*For any* valid crop profile data, creating a profile and then retrieving it should return the same data, and updates should be reflected in subsequent retrievals.
**Validates: Requirements 3.1, 3.2**

### Property 7: Multiple Crop Profiles Support
*For any* farmer, they should be able to create and maintain multiple active crop profiles simultaneously without conflicts.
**Validates: Requirements 3.3**

### Property 8: Crop Harvest State Transition
*For any* active crop profile, marking it as harvested should change its status to "harvested" and trigger a prompt for yield data.
**Validates: Requirements 3.4**

### Property 9: Crop Profile Input Validation
*For any* crop profile input with a future planting date or negative area, the platform should reject the input with a clear validation error.
**Validates: Requirements 3.5**

### Property 10: Recommendation Generation Completeness
*For any* valid recommendation criteria (location, soil data), the recommendation engine should return at least 3 crop options, each containing expected yield ranges, planting windows, and water requirements.
**Validates: Requirements 4.1, 4.2, 4.3**

### Property 11: Recommendation Fallback Behavior
*For any* recommendation request without soil test data, the engine should still generate recommendations using regional soil type averages.
**Validates: Requirements 4.4**

### Property 12: Disease Detection Performance
*For any* valid crop image upload, the disease detection service should return results within 10 seconds.
**Validates: Requirements 5.1**

### Property 13: Disease Detection Result Completeness
*For any* disease detection with confidence above 70%, the result should include disease identification, severity level, treatment recommendations, and be associated with the correct crop profile.
**Validates: Requirements 5.2, 5.4**

### Property 14: Low Confidence Detection Handling
*For any* disease detection with confidence below 70%, the platform should indicate uncertainty and suggest consulting local experts.
**Validates: Requirements 5.3**

### Property 15: Image Upload Validation
*For any* image upload, the platform should accept only JPEG, PNG, or WebP formats up to 10MB, and reject non-crop images with a clear error message.
**Validates: Requirements 5.5, 5.6**

### Property 16: Growth Stage Advisory Generation
*For any* crop profile transitioning to a new growth stage, the platform should generate stage-specific advisories covering irrigation, fertilization, and pest management.
**Validates: Requirements 6.1**

### Property 17: Weekly Summary Completeness
*For any* farmer, the weekly advisory summary should include upcoming tasks, weather outlook, and market trends.
**Validates: Requirements 6.3**

### Property 18: Farming Guidance Content
*For any* guidance request on a farming topic, the platform should return detailed instructions with visual aids where applicable.
**Validates: Requirements 6.4**

### Property 19: Advisory Tracking
*For any* advisory generated, the platform should track its delivery status and farmer acknowledgment.
**Validates: Requirements 6.5**

### Property 20: Market Price Data Completeness
*For any* crop type and location query, the market price service should return prices from multiple sources (mandi, wholesale, platform) with minimum, average, maximum values and last update date.
**Validates: Requirements 7.1, 7.3**

### Property 21: Price Change Notifications
*For any* crop with a price change exceeding 15% in 7 days, the platform should notify farmers who have relevant crop profiles.
**Validates: Requirements 7.5**

### Property 22: Listing Publication and State Management
*For any* valid listing data, creating a listing should publish it to the marketplace, and status updates (sold, pending, available) should be persisted and reflected in searches.
**Validates: Requirements 8.1, 8.4**

### Property 23: Listing Search Accuracy
*For any* search criteria (crop type, location, price range), the platform should return only listings that match all specified criteria, sorted by relevance.
**Validates: Requirements 8.2**

### Property 24: Interest Expression Notification
*For any* buyer expressing interest in a listing, the platform should notify the farmer and provide buyer contact information.
**Validates: Requirements 8.3**

### Property 25: Transaction Recording and Feedback
*For any* completed transaction, the platform should record all sale details and request feedback from both farmer and buyer.
**Validates: Requirements 8.5, 9.5**

### Property 26: Farmer Rating Display
*For any* farmer with completed transactions, the platform should calculate and display their average rating and transaction history.
**Validates: Requirements 8.6**

### Property 27: Buyer Search Radius
*For any* buyer search with crop type and location, the platform should return listings within 50km radius by default.
**Validates: Requirements 9.1**

### Property 28: Favorite Farmer Notifications
*For any* buyer who has favorited a farmer, the platform should send notifications when that farmer posts new listings.
**Validates: Requirements 9.2**

### Property 29: Listing View Completeness
*For any* listing viewed by a buyer, the display should include crop details, farmer information, location, and contact options.
**Validates: Requirements 9.3**

### Property 30: Buyer-Farmer Messaging
*For any* buyer and farmer pair, the platform should enable bidirectional messaging for negotiation and coordination.
**Validates: Requirements 9.4**

### Property 31: Offline Data Access
*For any* user who has previously loaded the platform online, essential interface components, crop profiles, advisories, and market prices should be accessible offline from cache.
**Validates: Requirements 10.1, 10.2**

### Property 32: Offline Image Queuing
*For any* crop image captured while offline, the platform should queue it for upload and automatically sync when connectivity is restored.
**Validates: Requirements 10.3, 10.4**

### Property 33: Offline Feature Messaging
*For any* feature requiring real-time data, attempting to access it while offline should display a clear message indicating internet connectivity is required.
**Validates: Requirements 10.5**

### Property 34: Touch Target Accessibility
*For any* interactive element (button, link, input), the touch target should be at least 44x44 pixels.
**Validates: Requirements 11.1**

### Property 35: Visual Icon Consistency
*For any* primary action, the UI should display both a visual icon and a text label.
**Validates: Requirements 11.2**

### Property 36: User Action Feedback
*For any* user action (form submission, data update, error), the platform should provide immediate visual feedback (loading indicator, success message, or error alert with recovery steps).
**Validates: Requirements 11.3, 11.5**

### Property 37: Navigation Hierarchy Limit
*For any* page in the platform, it should be reachable within a maximum of 3 levels from the home page.
**Validates: Requirements 11.4**

### Property 38: Rate Limiting Protection
*For any* login attempt sequence, after 5 failed attempts within 15 minutes, subsequent attempts should be blocked temporarily.
**Validates: Requirements 12.6**

### Property 39: Page Load Performance
*For any* page request, the platform should load and render within 3 seconds on a 3G mobile connection.
**Validates: Requirements 13.1**

### Property 40: Image Processing Performance
*For any* image submitted to the disease detection service, results should be returned within 10 seconds.
**Validates: Requirements 13.3**

### Property 41: Image Compression Quality
*For any* uploaded image, the platform should compress it to reduce bandwidth while maintaining sufficient quality for disease detection (quality score above acceptable threshold).
**Validates: Requirements 13.4**

### Property 42: Slow Query Logging
*For any* database query exceeding 2 seconds, the platform should log the query details for optimization review.
**Validates: Requirements 13.5**

### Property 43: Responsive Rendering
*For any* screen width between 320px and 1920px, the platform should render correctly with appropriate layout adaptations.
**Validates: Requirements 14.1**

### Property 44: Mobile Touch Adaptation
*For any* mobile device, the platform should adapt layout and navigation for touch-based interaction.
**Validates: Requirements 14.2**

### Property 45: Device Rotation Handling
*For any* device rotation, the platform should adjust layout appropriately without losing user data or form state.
**Validates: Requirements 14.3**

### Property 46: Responsive Image Optimization
*For any* device screen resolution and pixel density, the platform should serve appropriately sized images.
**Validates: Requirements 14.4**

### Property 47: Responsive Typography
*For any* device size, the platform should use typography that scales appropriately for readability.
**Validates: Requirements 14.5**

### Property 48: Analytics Event Tracking
*For any* user action (registration, feature usage, disease detection, transaction), the platform should log the event for analytics tracking.
**Validates: Requirements 15.1, 15.2**

### Property 49: Transaction Analytics Accuracy
*For any* set of transactions, the platform should correctly calculate average transaction values and volumes by region and crop type.
**Validates: Requirements 15.3**

### Property 50: Monthly Report Generation
*For any* month, the platform should generate reports on farmer outcomes including yield improvements and price realization.
**Validates: Requirements 15.4**

### Property 51: Analytics Data Anonymization
*For any* analytics data generated, individual user data should be anonymized to protect privacy (no PII in analytics).
**Validates: Requirements 15.5**

## Error Handling

### Error Categories

The platform implements comprehensive error handling across four categories:

1. **Validation Errors**: Input validation failures (invalid formats, out-of-range values)
2. **Authentication Errors**: Failed authentication, expired sessions, insufficient permissions
3. **Business Logic Errors**: Rule violations (e.g., harvesting a non-existent crop)
4. **System Errors**: Database failures, external service timeouts, unexpected exceptions

### Error Response Format

All API errors follow a consistent format:

```typescript
interface ErrorResponse {
  error: {
    code: string // Machine-readable error code
    message: string // Human-readable message in user's language
    details?: object // Additional context
    recoverySteps?: string[] // User-actionable steps
    timestamp: Date
    requestId: string // For support tracking
  }
}
```

### Error Handling Strategies

**Validation Errors:**
- Return 400 Bad Request with specific field errors
- Provide clear guidance on valid input formats
- Example: "Planting date cannot be in the future. Please select a date on or before today."

**Authentication Errors:**
- Return 401 Unauthorized for invalid/expired tokens
- Return 403 Forbidden for insufficient permissions
- Redirect to login page for web clients
- Example: "Your session has expired. Please log in again."

**Business Logic Errors:**
- Return 422 Unprocessable Entity
- Explain why the operation cannot be completed
- Example: "Cannot harvest crop: crop profile is already marked as harvested."

**System Errors:**
- Return 500 Internal Server Error for unexpected failures
- Return 503 Service Unavailable for external service failures
- Log full error details for debugging
- Show user-friendly message without technical details
- Example: "We're experiencing technical difficulties. Please try again in a few minutes."

### Retry and Fallback Strategies

**External Service Failures:**
- Weather API: Use cached data if available, show last update time
- Mandi Price API: Fall back to platform transaction prices
- SMS Gateway: Queue for retry, show in-app notification as backup

**Database Failures:**
- Implement connection pooling with automatic reconnection
- Use read replicas for query failures
- Queue write operations for retry

**AI/ML Service Failures:**
- Disease Detection: Return error with suggestion to retry or consult expert
- Recommendations: Fall back to rule-based recommendations if ML service unavailable

### Offline Error Handling

When offline:
- Queue operations that require connectivity (image uploads, transactions)
- Show clear indicators for queued operations
- Prevent operations that cannot be queued (real-time searches)
- Sync automatically when connectivity restored

### Rate Limiting

Implement rate limiting to prevent abuse:
- Login attempts: 5 per 15 minutes per phone number
- API requests: 100 per minute per user
- Image uploads: 10 per hour per user
- Return 429 Too Many Requests with retry-after header

## Testing Strategy

### Dual Testing Approach

The platform requires both unit testing and property-based testing for comprehensive coverage:

**Unit Tests:**
- Specific examples demonstrating correct behavior
- Edge cases (empty inputs, boundary values, special characters)
- Error conditions and validation failures
- Integration points between components
- Mock external dependencies (weather API, SMS gateway)

**Property-Based Tests:**
- Universal properties that hold for all inputs
- Comprehensive input coverage through randomization
- Minimum 100 iterations per property test
- Each test references its design document property
- Tag format: **Feature: agricultural-platform, Property {number}: {property_text}**

### Testing Framework Selection

**Backend (Node.js/TypeScript):**
- Jest for unit testing
- fast-check for property-based testing
- Supertest for API integration testing
- Mock Service Worker (MSW) for external API mocking

**Frontend (React/TypeScript):**
- Jest + React Testing Library for component testing
- fast-check for property-based testing
- Cypress for end-to-end testing
- Mock Service Worker for API mocking

**AI/ML Services (Python):**
- pytest for unit testing
- Hypothesis for property-based testing
- pytest-mock for mocking

### Property Test Configuration

Each property test must:
- Run minimum 100 iterations (configurable via environment variable)
- Use appropriate generators for input data
- Include a comment tag referencing the design property
- Test the universal quantification ("for all" statement)

Example property test structure:

```typescript
// Feature: agricultural-platform, Property 1: Authentication Flow Integrity
describe('Property 1: Authentication Flow Integrity', () => {
  it('should create valid session for any valid registration data', () => {
    fc.assert(
      fc.asyncProperty(
        userRegistrationArbitrary(),
        async (userData) => {
          // Register user
          const verificationResult = await authService.register(userData)
          expect(verificationResult.code).toBeDefined()
          
          // Authenticate with code
          const authToken = await authService.verifyPhone(
            userData.phone,
            verificationResult.code
          )
          
          // Verify session is valid
          const tokenPayload = await authService.validateToken(authToken.accessToken)
          expect(tokenPayload.userId).toBeDefined()
          expect(tokenPayload.phone).toBe(userData.phone)
          expect(tokenPayload.role).toBe(userData.role)
        }
      ),
      { numRuns: 100 }
    )
  })
})
```

### Test Data Generators

Implement generators for all domain objects:

```typescript
// User registration generator
const userRegistrationArbitrary = () => fc.record({
  name: fc.string({ minLength: 2, maxLength: 50 }),
  phone: fc.string({ minLength: 10, maxLength: 10 }).map(s => 
    s.replace(/\D/g, '').padStart(10, '0')
  ),
  role: fc.constantFrom('farmer', 'buyer'),
  location: locationArbitrary(),
  language: fc.constantFrom('en', 'hi', 'ta', 'te', 'mr', 'bn', 'gu')
})

// Crop profile generator
const cropProfileArbitrary = () => fc.record({
  cropType: fc.constantFrom('rice', 'wheat', 'cotton', 'sugarcane', 'maize'),
  plantingDate: fc.date({ max: new Date() }),
  area: fc.float({ min: 0.1, max: 100 }),
  soilType: fc.constantFrom('clay', 'sandy', 'loamy', 'black', 'red', 'alluvial'),
  irrigationMethod: fc.constantFrom('rainfed', 'drip', 'sprinkler', 'flood', 'canal')
})

// Listing generator
const listingArbitrary = () => fc.record({
  cropType: fc.constantFrom('rice', 'wheat', 'cotton', 'sugarcane', 'maize'),
  quantity: fc.float({ min: 1, max: 1000 }),
  unit: fc.constantFrom('kg', 'quintal', 'ton'),
  pricePerUnit: fc.float({ min: 10, max: 10000 }),
  qualityGrade: fc.constantFrom('premium', 'standard', 'commercial'),
  availableFrom: fc.date({ min: new Date() })
})
```

### Unit Test Coverage

Target minimum 80% code coverage with focus on:

**Critical Paths:**
- Authentication and authorization flows
- Payment and transaction processing
- Disease detection and recommendation logic
- Data validation and sanitization

**Edge Cases:**
- Empty inputs, null values, undefined
- Boundary values (min/max dates, prices, quantities)
- Special characters in text inputs
- Large file uploads
- Concurrent operations

**Error Conditions:**
- Invalid authentication tokens
- Expired sessions
- Database connection failures
- External API timeouts
- Invalid image formats
- Rate limit exceeded

### Integration Testing

Test integration points:
- Frontend ↔ Backend API
- Backend ↔ Database
- Backend ↔ AI/ML Services
- Backend ↔ External APIs (Weather, Mandi Prices, SMS)

### End-to-End Testing

Critical user flows:
1. Farmer registration → crop profile creation → disease detection → listing creation
2. Buyer registration → search listings → express interest → complete transaction
3. Farmer receives advisory → acknowledges → views market prices → updates listing
4. Offline usage → queue operations → sync when online

### Performance Testing

- Load testing: 10,000 concurrent users
- Stress testing: Gradual load increase to find breaking point
- Spike testing: Sudden traffic spikes
- Endurance testing: Sustained load over 24 hours
- API response time: 95th percentile under 500ms
- Database query performance: No queries over 2 seconds

### Security Testing

- Penetration testing for common vulnerabilities (OWASP Top 10)
- Authentication bypass attempts
- SQL injection testing
- XSS and CSRF testing
- Rate limiting verification
- Data encryption verification
- Session management testing

### Accessibility Testing

- Screen reader compatibility
- Keyboard navigation
- Color contrast ratios (WCAG AA)
- Touch target sizes
- Voice input functionality
- Text scaling (up to 200%)

### Multilingual Testing

- Verify all UI text is translatable
- Test with actual translations (not just English)
- Verify text expansion doesn't break layouts
- Test RTL languages if added in future
- Verify date/number formatting for locales

### Mobile Testing

- Test on actual devices (Android, iOS)
- Various screen sizes (320px to 428px width)
- Different network conditions (2G, 3G, 4G, WiFi)
- Offline functionality
- Touch gestures
- Device rotation
- Camera integration for image capture

### Continuous Integration

- Run all unit tests on every commit
- Run property tests on pull requests
- Run integration tests on staging deployment
- Run E2E tests before production deployment
- Automated security scanning
- Performance regression testing

### Test Environment Strategy

**Local Development:**
- Docker Compose for local services
- Mock external APIs
- Seed data for testing

**CI/CD Pipeline:**
- Isolated test databases
- Mock external services
- Parallel test execution

**Staging:**
- Production-like environment
- Real external API integrations (test accounts)
- Anonymized production data subset

**Production:**
- Monitoring and alerting
- Error tracking (Sentry or similar)
- Performance monitoring (New Relic or similar)
- User analytics (privacy-compliant)

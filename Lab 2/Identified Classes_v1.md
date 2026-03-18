# Identified Classes
## Entity Classes
---
### 1. User
#### a. Class Attributes
    - UserID
    - Username
    - Password
    - Preferences
    - Email Address
#### b. Class Methods
    - CreateAccount()
    - UpdateAccount()
    - Login()

---
### 2. Preschool
#### a. Class Attributes:
    - PreSchoolID
    - Name, Address
    - Reviews
    - Pricing
    - Programme
    - Vacancy
    - ContactDetails
    - SubsidyEligibility
    - StaffDetails
    - SafetyPractices
    - Meals
    - Policies
    - LicenceTypes
    - Location
#### b. Class Methods:
    - getDetails()
    - updateDetails()

### 3. SearchQuery (Represents a search query made by the user.)
#### a. Class Attributes
    - QueryType
    - Filters
#### b. Class Methods
    - createQuery()

### 4. SupportServiceAgency
#### a. Class Attributes: 
    - AgencyID
    - Name
    - Address
    - ContactDetails
    - ServicesOffered
    - HoursOfOperation
    - Location
#### b. Class Methods:
    - getDetails()
    - updateAgency()

### 5. FinancialSupportScheme
#### a. Class Attributes: 
    - SchemeID
    - Name
    - EligibilityCriteria
    - ApplicationProcess
    - ContactDetails
#### b. Class Methods:
    - getDetails()
    - updateScheme()
    - bookmarkScheme()
    - listAllSchemes()

### 6. NearbyAmenity
#### a. Class Attributes: 
    - AmenityID
    - Type
    - Name
    - Address
    - OperatingHours
    - Location
#### b. Class Methods:
    - getAmenityDetails()
    - updateAmenity()

## Boundary Classes:
### 1. UserInterface
#### a. Attributes:
    - Categories
    - Position
#### b. Methods:
    - displayMenu()
    - navigateToSection()
    
### 2. PreSchoolDetailPage
#### Methods:
    - displayDetails()

### 3. RecommendationForm
#### Methods:
    - submitForm()
    - resetForm()

### 4. SupportServicesMap
#### Attributes: 
    - AgencyLocations
#### Methods:
    - displayMap()
    - getDirections()
    - updateMap()

### 5. FinancialSupportPage
#### Methods:
    - displayScheme()
    - updatePage()

### 6. NearbyAmenitiesPage
#### Methods:
    - displayAmenity()
    - getDirections()
    - updatePage()

---
## Control Classes:
### 1. PreSchoolController
#### Class Methods:
    - addPreSchool()
    - getPreSchoolDetails()
    - updatePreSchool()
    - deletePreSchool()

### 2. SearchController
#### Methods:
    - createQuery()
    - search()
    - updateQuery()

### 3. AI_RecommendationController
#### Class Attributes: 
    - Filters (Location, Budget, Needs)
#### Class Methods:
    - generateRecommendations()
    - filterResults()

### 4. MapController
#### Class Methods:
    - displayMap()
    - getDirections()
    - updateMap()
    - getLocation()

### 5. FinancialSupportController
#### Class Methods:
    - addScheme()
    - getSchemeDetails()
    - updateScheme()
    - deleteScheme()

### 6. NearbyAmenitiesController
#### Class Methods:
    - addAmenity()
    - getAmenityDetails()
    - updateAmenity()
    - deleteAmenity()

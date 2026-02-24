📒 Lab04 – iOS Notes App with Firebase Authentication & Firestore

An iOS Notes application built using SwiftUI, integrated with Firebase Authentication and Cloud Firestore.
This project demonstrates user authentication, real-time database operations, and CRUD functionality in a mobile computing lab project.

## 🚀 Features

* 🔐 User Sign Up & Sign In (Email & Password)
* 🔓 Secure Sign Out
* 📝 Add Notes
* 📖 View Notes (Real-time updates)
* 📖 No access to each other's note
* ☁️ Cloud-based storage using Firebase Firestore
* 🔄 Real-time data synchronization

## 🛠 Technologies Used

* SwiftUI
* Firebase Authentication
* Cloud Firestore
* Xcode
* MVVM Architecture

Firebase Services Used:

* Firebase
* Firebase Authentication
* Cloud Firestore

## 📂 Project Structure

Lab04
│
├── RootView.swift          // Handles authentication state
├── ContentView.swift       // Displays notes list
├── AddNoteView.swift       // Add new note UI
├── AuthViewModel.swift     // Authentication logic
├── NoteViewModel.swift     // Firestore CRUD operations
├── GoogleService-Info.plist

## 🏗 Architecture

This project follows the MVVM (Model-View-ViewModel) architecture:

* Model → 'Note' struct
* View → SwiftUI Views (RootView, ContentView, AddNoteView)
* ViewModel → AuthViewModel, FirestoreManager

## 🔐 Authentication Flow

1. User enters email & password.
2. AuthViewModel calls Firebase Authentication.
3. On success:

   * isSignedIn = true
   * User redirected to Notes screen.
4. On Sign Out:

   * Firebase session cleared.
   * User returned to login screen.

## 🗄 Firestore Database Structure

users (collection)
   └── userUID (document)
        └── notes (subcollection)
             └── noteID (document)
                    ├── title: String
                    └── content: String

Each user has their own notes collection stored securely.

## 📸 Screenshots & Screen Recording

Screenshots and screen recording of the application are included in the repository to demonstrate:

* Login & Sign Up screen
* Notes list screen
* Add Note functionality
* Real-time updates

## ⚙️ Setup Instructions

### 1️⃣ Clone the Repository

git clone https://github.com/EshaSaha3/Lab04.git

### 2️⃣ Open in Xcode

Open 'Lab04.xcodeproj' in Xcode.

### 3️⃣ Firebase Setup

1. Go to Firebase Console
2. Create a new iOS app project.
3. Download 'GoogleService-Info.plist'.
4. Add it to your Xcode project.
5. Enable:

   * Email/Password Authentication
   * Cloud Firestore

### 4️⃣ Install Firebase SDK

Use Swift Package Manager in Xcode:
https://github.com/firebase/firebase-ios-sdk

Add:

* FirebaseAuth
* FirebaseFirestore

## 🎯 Learning Outcomes

* Understanding Firebase Authentication workflow
* Implementing Firestore real-time database
* Managing user-based data isolation
* Applying MVVM architecture in SwiftUI
* Handling asynchronous Firebase operations

## 📌 Future Improvements

* Add note editing UI
* Add timestamps
* Add search functionality
* Add offline support
* Improve UI/UX design

## 👩‍💻 Author

Developed as part of Mobile Computing Lab coursework.

## 📄 License

This project is for academic and learning purposes.

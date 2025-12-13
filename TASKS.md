# 📋 Digital Wardrobe - Task List

Based on the Project Requirements Document (`pr.md`)

**Backend:** Supabase (PostgreSQL + Auth + Storage)

---

## Phase 1: Setup & Authentication

| # | Task | Description | Status |
|---|------|-------------|--------|
| 1.1 | Project Setup | Create Android project with Kotlin, configure Gradle, set min SDK to API 26+ | ✅ |
| 1.2 | Supabase Integration | Set up Supabase project, add `supabase-kt` SDK, configure dependencies | ⬜ |
| 1.3 | Supabase Authentication Setup | Configure Email/Password authentication in Supabase Dashboard | ⬜ |
| 1.4 | Login Screen UI | Design and implement login screen following Material Design | ⬜ |
| 1.5 | Signup Screen UI | Design and implement signup/registration screen | ⬜ |
| 1.6 | Authentication Logic | Implement Supabase Auth login/signup/logout functionality | ⬜ |
| 1.7 | Profile Management Screen | Create screen for users to update personal details | ⬜ |
| 1.8 | Navigation Setup | Set up navigation component for screen flow | ⬜ |

---

## Phase 2: Image Capture & Storage

| # | Task | Description | Status |
|---|------|-------------|--------|
| 2.1 | Supabase Storage Setup | Configure Storage buckets and policies for images | ⬜ |
| 2.2 | Supabase Database Setup | Design and create PostgreSQL tables (users, garments, outfits) | ⬜ |
| 2.3 | Body Photo Upload UI | Create screen for capturing/uploading full-body photo | ⬜ |
| 2.4 | Camera Integration | Implement camera capture functionality | ⬜ |
| 2.5 | Gallery Picker | Implement image picker from device gallery | ⬜ |
| 2.6 | Garment Upload UI | Create screen for uploading individual clothing items | ⬜ |
| 2.7 | Metadata Tagging UI | Create form for tagging garments (Type, Color, Formality, Fit/Cut) | ⬜ |
| 2.8 | Image Upload to Supabase | Implement photo upload to Supabase Storage | ⬜ |
| 2.9 | Metadata Storage | Save garment metadata to Supabase PostgreSQL | ⬜ |
| 2.10 | Wardrobe Gallery View | Create grid view displaying all uploaded garments (Supabase) | ⬜ |
| 2.11 | Garment Detail/Edit Screen | Allow viewing and editing garment metadata (Supabase) | ⬜ |

---

## Phase 3: AI Core Integration

| # | Task | Description | Status |
|---|------|-------------|--------|
| 3.1 | TensorFlow Lite Setup | Add TFLite dependencies, configure project | ⬜ |
| 3.2 | Segmentation Model Integration | Integrate clothing segmentation model (DeepLabV3 or similar) | ⬜ |
| 3.3 | Garment Segmentation Implementation | Implement automatic silhouette mask creation for clothing | ⬜ |
| 3.4 | Pose Detection Model Integration | Integrate pose/body landmark detection model | ⬜ |
| 3.5 | Body Landmark Detection Implementation | Detect key anatomical points (shoulders, waist, hips) | ⬜ |
| 3.6 | Image Warping Logic | Implement Thin Plate Spline (TPS) warping algorithm | ⬜ |
| 3.7 | Garment Overlay Rendering | Render segmented clothing onto body photo | ⬜ |
| 3.8 | Processing Optimization | Optimize to achieve <3 second rendering time | ⬜ |

---

## Phase 4: Visualization & Logic

| # | Task | Description | Status |
|---|------|-------------|--------|
| 4.1 | Compatibility Matrix Definition | Define rules for garment type combinations | ⬜ |
| 4.2 | Formality Matching Rules | Implement formality-based filtering (no Formal + Athletic) | ⬜ |
| 4.3 | Outfit Combination Algorithm | Generate compatible outfit combinations from wardrobe | ⬜ |
| 4.4 | Outfit List UI | Display generated outfit combinations in scrollable list | ⬜ |
| 4.5 | Visualization Screen | Create main try-on visualization screen | ⬜ |
| 4.6 | Interactive Selection | Implement tap-to-preview outfit functionality | ⬜ |
| 4.7 | Save Outfit Feature | Allow users to save favorite outfits to Supabase | ⬜ |
| 4.8 | Saved Outfits Gallery | Create screen to view saved outfits | ⬜ |
| 4.9 | Share Outfit Feature | Implement image sharing to social/messaging apps | ⬜ |

---

## Phase 5: Testing & Launch

| # | Task | Description | Status |
|---|------|-------------|--------|
| 5.1 | Unit Testing | Write unit tests for core logic (algorithms, validation) | ⬜ |
| 5.2 | UI Testing | Implement Espresso UI tests for critical flows | ⬜ |
| 5.3 | Performance Testing | Benchmark rendering times, optimize bottlenecks | ⬜ |
| 5.4 | Image Quality Validation | Test segmentation/warping output quality | ⬜ |
| 5.5 | Bug Fixing | Address issues found during testing | ⬜ |
| 5.6 | App Icon Design | Create high-quality launcher icon | ⬜ |
| 5.7 | Promotional Screenshots | Capture screenshots for Play Store listing | ⬜ |
| 5.8 | Store Listing Content | Write app description, feature list, privacy policy | ⬜ |
| 5.9 | AAB Generation | Build signed Android App Bundle | ⬜ |
| 5.10 | Play Store Submission | Submit to Google Play Console for review | ⬜ |

---

## Summary

| Phase | Task Count | Completed |
|-------|------------|-----------|
| Phase 1: Setup & Authentication | 8 tasks | 1/8  |
| Phase 2: Image Capture & Storage | 11 tasks | 0/11  |
| Phase 3: AI Core Integration | 8 tasks | 0/8 |
| Phase 4: Visualization & Logic | 9 tasks | 0/9 |
| Phase 5: Testing & Launch | 10 tasks | 0/10 |
| **Total** | **46 tasks** | **1/46** |

---

## Status Legend

- ⬜ Not Started
- 🔄 In Progress
- ✅ Completed
- ⏸️ On Hold
- ❌ Cancelled

---

## Notes

> Update the status column as you progress through each task.
> Reference `pr.md` for detailed requirements on each feature.
> Backend migrated from Firebase to **Supabase** for cost savings.

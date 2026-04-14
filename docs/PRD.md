# PRD: Jot — Instant Voice Notes

> *Just jot it.*

## Problem Statement

When a person is walking down the street and a thought strikes — an idea, a task, a reminder — they lose it before they can write it down. Opening an app, unlocking the phone, and finding the input field takes 5–15 seconds and requires full attention. By that moment the thought is gone, or the person decides "I'll write it down later" — and never does.

Existing solutions (Voice Memos, Notes, Notion) solve the problem of organizing notes, but not the problem of capturing them quickly. There is no product where the path from impulse to saved text is a single physical action.

---

## Solution

The app registers as a target for the Action Button (iPhone 15 Pro / 16) and Back Tap (iPhone 8+, iOS 14+). The user presses the button — the microphone activates and a minimal waveform overlay appears on the Lock Screen. They release — the voice is converted to text on-device via SFSpeechRecognizer. A push notification shows the first 30 characters as confirmation. The note is saved locally. The phone never needs to be unlocked.

---

## User Stories

1. As a user walking on the street, I want to press a physical button and immediately start dictating, so that I can capture a thought without unlocking my phone.
2. As a user with iPhone 15 Pro or 16, I want to assign the Action Button to this app, so that I have a dedicated hardware trigger for voice notes.
3. As a user with iPhone 8 through 15 (non-Pro), I want to use Back Tap (double tap on the back panel) as a trigger, so that I can capture notes without needing the Action Button.
4. As a user with a locked phone, I want to see a minimal recording overlay on the Lock Screen, so that I know the recording has started without unlocking.
5. As a user recording a note, I want the overlay to show an audio waveform animation, so that I have visual confirmation that my voice is being captured.
6. As a user who finished dictating, I want to receive a push notification with the first 30 characters of my transcribed note, so that I can confirm the speech-to-text worked correctly without opening the app.
7. As a user, I want the transcription to happen on-device, so that my thoughts remain private and work without internet connection.
8. As a user, I want the entire flow (button press to saved note) to complete in under 2 seconds after I release the button, so that the experience feels instant.
9. As a user opening the app, I want to see a chronological list of my notes newest-first, so that I can quickly review recent thoughts.
10. As a user reading a note, I want to swipe or tap to mark it as read, so that I can track which thoughts I've already processed.
11. As a user who processed a note, I want to delete it, so that my list stays clean and relevant.
12. As a first-time user, I want a step-by-step onboarding guide with a direct deeplink to iOS Settings, so that I can set up Back Tap or Action Button without searching through settings myself.
13. As a user setting up the trigger, I want animated visual instructions showing exactly which setting to tap, so that I don't get confused in iOS Settings.
14. As a PRO user, I want to export a note directly to Apple Reminders, so that it becomes an actionable task.
15. As a PRO user, I want to export a note to Apple Notes, so that I can elaborate on it later with full formatting.
16. As a PRO user, I want to choose a default export destination (Reminders or Notes), so that the export action is one tap.
17. As a user, I want haptic feedback when I press the trigger, so that I know recording has started even when the phone is in my pocket.
18. As a user, I want haptic feedback when I release the trigger, so that I know recording has stopped.
19. As a user who received a push notification, I want to tap it to open the note directly, so that I can edit or export it immediately.
20. As a user, I want to edit a saved note's text, so that I can fix speech-to-text errors.
21. As a user, I want to see the timestamp of each note, so that I can recall the context of when I had the thought.
22. As a user, I want the app to request microphone permission with a clear explanation, so that I understand why it's needed before granting access.
23. As a user, I want the app to request speech recognition permission with a clear explanation, so that I trust the on-device processing claim.
24. As a user, I want push notification permission requested at a moment when I understand its value, so that I don't dismiss it by default.

---

## Implementation Decisions

### Modules

- **AudioCaptureService** — manages AVAudioSession lifecycle, microphone permissions, raw audio capture. Interface: `startRecording()`, `stopRecording() async throws -> AudioData`. All AVFoundation complexity is hidden behind this interface.

- **SpeechTranscriptionService** — wraps SFSpeechRecognizer, handles locale detection and recognition permissions. Interface: `transcribe(_ audio: AudioData) async throws -> String`. Stateless — takes audio, returns text.

- **NoteRepository** — SwiftData persistence layer. Interface: `save(text:)`, `fetchAll() -> [Note]`, `markAsRead(id:)`, `delete(id:)`. Note model: `id: UUID`, `text: String`, `createdAt: Date`, `isRead: Bool`.

- **RecordingCoordinator** — orchestrates the full capture flow: trigger fired → AudioCaptureService.start → AudioCaptureService.stop → SpeechTranscriptionService.transcribe → NoteRepository.save → NotificationService.notify. Single entry point for recording, called from both Action Button and Back Tap handlers.

- **NotificationService** — manages UNUserNotificationCenter, requests permission, schedules local notification with note preview. Interface: `requestPermission()`, `notifyNoteSaved(preview: String, noteId: UUID)`.

- **OnboardingFlow** — multi-step SwiftUI flow that detects device model to show Action Button vs Back Tap instructions. Uses `UIApplication.open` with deep links to iOS Settings (`App-prefs:root=Accessibility`). Stores completion state in UserDefaults.

- **RecordingOverlayView** — SwiftUI view presented on Lock Screen via app extension. Shows animated waveform during recording. Minimal UI — waveform only.

- **NotesListView** — SwiftUI view. List of notes, newest first. Each row: text preview + relative timestamp + read/unread indicator. Swipe actions: mark as read, delete. Tap: full note view with edit and export.

- **IntegrationService** (PRO) — exports Note to Apple Reminders (`EKReminder`) or Apple Notes. Interface: `exportToReminders(_ note: Note) async throws`, `exportToNotes(_ note: Note) async throws`.

### Architecture

- App Extension (Intents Extension) required for Lock Screen recording without full app launch
- SwiftData `@Model` for Note entity, `ModelContainer` injected via SwiftUI environment
- `RecordingCoordinator` implemented as `@Observable` singleton
- StoreKit 2 (`Product.purchase()`) for PRO paywall

### Technical Notes

- `SFSpeechRecognizer` requires `NSSpeechRecognitionUsageDescription` in Info.plist
- Action Button registration via `AppShortcutsProvider` (iOS 17+)
- Back Tap assigned via Settings → Accessibility → Touch → Back Tap
- `SFSpeechRecognizer` has 1-minute limit per recognition request

---

## Testing Decisions

**What makes a good test:**
- Tests verify observable behavior through public interfaces, not internal implementation
- Tests pass when behavior is correct regardless of refactoring internals
- Each test covers one specific behavior with a clear arrange-act-assert structure

**Modules to test:**

- **SpeechTranscriptionService** — inject mock SFSpeechRecognizer. Test: returns transcribed text, throws on permission denied, throws on audio too short.
- **NoteRepository** — use in-memory SwiftData `ModelContainer`. Test: save persists note, fetchAll returns sorted by date descending, markAsRead updates isRead, delete removes note.
- **RecordingCoordinator** — inject mock AudioCaptureService, mock SpeechTranscriptionService, mock NoteRepository, mock NotificationService. Test: successful flow saves note and notifies, audio capture failure does not save, transcription failure does not save, notification receives correct 30-char preview.
- **NotificationService** — inject mock UNUserNotificationCenter. Test: schedules notification with correct body, deeplink contains noteId.
- **AudioCaptureService** — integration test with real AVAudioSession (simulator). Test: starts without throwing when permission granted, throws when permission denied.

---

## Out of Scope

- Android support (v2)
- Whisper API or cloud STT
- AI tagging or categorization of notes
- Search within notes
- Folders or collections
- Sharing notes to other people
- iCloud sync between devices
- Apple Watch companion app
- Home Screen / Lock Screen widgets
- Notion / Obsidian integrations (PRO v2)
- Markdown formatting in notes
- Audio playback of original recording

---

## Further Notes

- Recording on Lock Screen without unlock requires an App Extension — this is the highest technical risk item and should be the first spike in implementation.
- PRO paywall via StoreKit 2.
- Highest technical risk: Lock Screen recording without unlock (App Extension spike should be first).

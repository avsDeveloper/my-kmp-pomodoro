# iOS Notification Debugging Guide

## Changes Made

I've updated the iOS notification system with the following improvements:

### 1. **Better Notification Delegate Control**
- The `NotificationDelegate` now has a `shouldShowInForeground` flag that controls whether notifications appear when the app is active
- This allows precise control over when notifications are shown

### 2. **Clear Decision Logic**
The notification system now follows this logic:

**When to ALWAYS show (with foreground display):**
- ✅ Session completed (`TimerState.COMPLETED`)
- ✅ New session started (session count changes)

**When to show ONLY in background:**
- ✅ Timer running in background
- ✅ Timer paused in background

**When to SKIP:**
- ❌ Timer running/paused when app is in foreground
- ❌ Timer is IDLE (reset/stopped)

### 3. **Enhanced Logging**
Added comprehensive logging with 🔔 emoji prefix to track:
- App state (foreground/background)
- Notification decisions
- Permission status
- Delivery status

## How to Debug

### Step 1: Enable Console Logs
1. Open Xcode
2. Run the iOS app
3. Open the **Debug Console** (View → Debug Area → Activate Console)
4. Look for logs starting with `🔔 iOS:`

### Step 2: Test Scenarios

#### Test 1: Foreground Behavior
1. Keep app open (foreground)
2. Tap "Start" button
3. **Expected**: No notification should appear (you're watching the timer)
4. **Check logs for**: `🔔 iOS: Skipping notification - app in foreground and timer is running/paused`

#### Test 2: Background Behavior
1. Start the timer
2. Press Home button (send app to background)
3. **Expected**: Notification appears showing "Pomodoro in progress - Work Session - Session X"
4. **Check logs for**: `🔔 iOS: Showing notification - app in background`

#### Test 3: Session Completion
1. Let a session complete (or use a short timer for testing)
2. **Expected**: Notification appears with sound regardless of foreground/background
3. **Check logs for**: `🔔 iOS: Session completed - showing notification regardless of app state`

#### Test 4: Session Start
1. Tap "Start Next Session" after a completion
2. **Expected**: Notification appears showing "Work Session Started - Session X"
3. **Check logs for**: `🔔 iOS: New session started - showing notification regardless of app state`

### Step 3: Check Notification Permissions
Look for this log on app startup:
```
🔔 iOS: ✅ Notification Permission granted: true
```

If you see `false`, you need to:
1. Open Settings app
2. Go to your app
3. Enable Notifications

## Common Issues & Solutions

### Issue 1: No Notifications at All
**Check:**
- Notification permissions granted? Look for `Notification Permission granted: true` in logs
- Is `IOSPomodoroService` initialized? Look for `🔔 iOS: IOSPomodoroService initialized`
- Is the service being called? Look for `startService called` or `updateService called`

### Issue 2: Notifications Show in Foreground When They Shouldn't
**Check:**
- App state detection: Look for `App state check - FOREGROUND` or `BACKGROUND`
- Delegate behavior: Look for `shouldShowInForeground: true/false`

### Issue 3: Notifications Don't Show in Background
**Check:**
- Is app actually in background? Look for `App state check - BACKGROUND`
- Is notification being created? Look for `Creating notification - Title: '...'`
- Any errors? Look for `❌ Error showing notification`

## Log Patterns to Look For

### Successful Flow (Background)
```
🔔 iOS: startService called - State: RUNNING, Session: 1
🔔 iOS: State check - Previous: null, Current: RUNNING, Changed: true
🔔 iOS: First notification - will update
🔔 iOS: showNotification called - State: RUNNING, Session: 1, forceShow: false
🔔 iOS: App state check - BACKGROUND
🔔 iOS: Showing notification - app in background
🔔 iOS: Creating notification - Title: 'Pomodoro in progress', Body: 'Work Session - Session 1'
🔔 iOS: Adding notification request to notification center
🔔 iOS: ✅ Notification request added successfully
🔔 iOS: Delivered notifications count: 1
```

### Successful Skip (Foreground)
```
🔔 iOS: startService called - State: RUNNING, Session: 1
🔔 iOS: showNotification called - State: RUNNING, Session: 1, forceShow: false
🔔 iOS: App state check - FOREGROUND
🔔 iOS: Skipping notification - app in foreground and timer is running/paused
🔔 iOS: State tracked - State: RUNNING, Type: WORK, Count: 1
```

### Session Completion (Always Show)
```
🔔 iOS: updateService called - State: COMPLETED, Session: 1
🔔 iOS: Session completed - showing notification regardless of app state
🔔 iOS: showNotification called - State: COMPLETED, Session: 1, forceShow: true
🔔 iOS: Force showing notification (session event)
🔔 iOS: Creating notification - Title: 'Work Session Completed!', Body: 'Session 1 finished'
🔔 iOS: Sound enabled for session completion/start
🔔 iOS: ✅ Notification request added successfully
```

## Testing Commands

If you want to see all logs related to notifications:
```bash
# In Xcode console, filter by typing: 🔔
```

## Next Steps

1. Run the app and share the console logs (filter by `🔔 iOS:`)
2. Test each scenario above
3. Note which specific scenario is not working as expected
4. Share the logs for that scenario

The extensive logging will help us pinpoint exactly where the issue is occurring.


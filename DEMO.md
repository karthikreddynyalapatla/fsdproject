# SafeHer - 2-Minute Demo Script

This script guides you through the entire SafeHer application flow in ~2 minutes.

## Prerequisites

1. Backend running on `http://localhost:5000`
2. Frontend running on `http://localhost:5500`
3. Browser console open for debugging (F12)

## Demo Flow

### Step 1: Registration (30 seconds)

1. Open `http://localhost:5500/html/login.html`
2. Click **"Don't have an account? Sign up"** tab
3. Fill in:
   - **Name:** Jane Demo User
   - **Email:** jane.demo@example.com
   - **Password:** demoPass123
   - **Confirm Password:** demoPass123
   - **Check:** "I agree to the terms"
4. Click **"Create Account"**
5. See success message: "Account created successfully"
6. **Expected:** Redirected to device setup page automatically

---

### Step 2: Device Setup & Permissions (45 seconds)

**Page:** `http://localhost:5500/html/device-connect.html`

1. **GPS Permission:**
   - Click "✓ Enable GPS" button
   - Browser prompt: Grant Location permission
   - Click "Allow" on browser dialog
   - Button changes to "✓ GPS Enabled"
   - See coordinates displayed below

2. **Notification Permission:**
   - Click "🔔 Enable Notifications" button
   - Browser prompt: Allow notifications
   - Click "Allow"
   - Button changes to "✓ Notifications Enabled"

3. **Motion Sensors:**
   - Click "⚡ Enable Device Motion" button
   - See real-time values: X, Y, Z acceleration
   - Button changes to "✓ Motion Enabled"

4. **Camera (optional):**
   - Click "📷 Enable Camera" button
   - Browser prompt: Allow camera access
   - Click "Allow"

5. **Microphone (optional):**
   - Click "🎤 Enable Microphone" button
   - Browser prompt: Allow microphone
   - Click "Allow"

6. **Background Location (optional):**
   - Click "🌍 Enable Background Location"
   - See confirmation

7. Click **"Continue to Monitoring"** button at bottom

**Expected Output:**
```
Device Name: Jane Demo User's Device
GPS: ✓ Enabled (lat: 37.7749, lon: -122.4194)
Notifications: ✓ Enabled
Motion: ✓ Enabled (X: 0.2, Y: 0.1, Z: 0.5)
```

---

### Step 3: Live Risk Monitoring (30 seconds)

**Page:** `http://localhost:5500/html/auto-monitor.html`

1. **View Live Metrics** (updating every 3 seconds):
   - 📍 GPS: Real-time coordinates
   - 🔄 Accelerometer: X, Y, Z motion
   - 💓 Heart Rate: Calculated from pattern
   - ⚡ Activity Level: Low/Medium/High
   - 😴 Fatigue Level: 0-100%

2. **View Risk Assessment** (center card):
   - Risk Score: 0.35 (35%)
   - Risk Level: **SAFE** (green)
   - Risk Trend: Chart showing history

3. **View Threat Indicators**:
   - Live Threat Indicators card
   - Motion data visualization
   - Activity patterns

4. **View Recent Events**:
   - Timeline shows all recorded events
   - Timestamps and locations

---

### Step 4: Risk Simulation (15 seconds)

To see different risk levels, you can simulate scenarios:

#### Scenario A: Increase Risk (Hazard Location)
```javascript
// Open browser console (F12) and paste:
fetch('http://localhost:5000/api/monitor/analyze', {
  method: 'POST',
  headers: {
    'Authorization': `Bearer ${JSON.parse(localStorage.getItem('safeher_auth')).token}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    latitude: 37.7749,
    longitude: -122.4194,
    motionX: 2.0,
    motionY: 1.5,
    motionZ: 1.2,
    location: 'hazard',
    hour_of_day: 2,
    fatigueLevel: 0.8
  })
}).then(r => r.json()).then(d => console.log('Risk:', d.riskLevel, 'Score:', d.risk_score));
```

**Expected:** Risk Level changes to **DANGER** (red)

#### Scenario B: Safe Location
```javascript
fetch('http://localhost:5000/api/monitor/analyze', {
  method: 'POST',
  headers: {
    'Authorization': `Bearer ${JSON.parse(localStorage.getItem('safeher_auth')).token}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    latitude: 37.7749,
    longitude: -122.4194,
    motionX: 0.1,
    motionY: 0.05,
    motionZ: 0.1,
    location: 'safe',
    hour_of_day: 14,
    fatigueLevel: 0.2
  })
}).then(r => r.json()).then(d => console.log('Risk:', d.riskLevel, 'Score:', d.risk_score));
```

**Expected:** Risk Level **SAFE** (green), Score ~0.2

---

### Step 5: Emergency Contacts (20 seconds)

1. Scroll down or click "Contacts" section
2. **View Contacts Modal:**
   - Click "👥 View Contacts" button
   - Modal opens showing contacts list

3. **Add Emergency Contact:**
   - Click "➕ Add Contact" button
   - Fill form:
     - **Name:** Mom
     - **Phone:** 9876543210
     - **Email:** mom@example.com
     - **Relationship:** Parent
   - Click "Save Contact"
   - Modal shows new contact

4. **Delete Contact (optional):**
   - Click "🗑️ Delete" on contact
   - Confirm in alert

---

### Step 6: SOS Alert (10 seconds)

1. **Trigger Emergency SOS:**
   - Click large red **"🚨 SOS Alert"** button (center page)
   - Browser shows notification: "Emergency SOS triggered!"
   - SOS event recorded with current location

2. **View SOS Confirmation:**
   - Check console: `POST /api/sos/ 201`
   - Emergency contacts would receive notification (in production)

---

### Step 7: Risk History (15 seconds)

1. **View History Modal:**
   - Click "📊 Risk History" button
   - Modal opens with:
     - Line chart showing risk scores over time
     - Statistics (average, max, min risk)
     - Table of all past risk analyses

2. **View Details:**
   - Each row shows timestamp, risk level, location
   - Recommendation text visible

---

### Step 8: Logout & Re-login (15 seconds)

1. **Logout:**
   - Click "🚪 Logout" button (bottom right)
   - Redirected to login page
   - Session cleared from localStorage

2. **Login Again:**
   - Fill email: `jane.demo@example.com`
   - Fill password: `demoPass123`
   - Click "Login"
   - Session restored
   - Redirected to device setup (if first time)
   - Or monitor page (if returning user)

---

## Expected Total Time: ~2 minutes

```
Registration:        30 seconds ✓
Device Setup:        45 seconds ✓
Live Monitoring:     30 seconds ✓
Risk Simulation:     15 seconds ✓
Contacts:            20 seconds ✓
SOS Alert:           10 seconds ✓
Risk History:        15 seconds ✓
Logout & Login:      15 seconds ✓
─────────────────────────────────
TOTAL:              180 seconds (3 minutes) ✓
```

---

## Testing Checklist

Mark off as you complete each:

### Authentication
- [ ] Register new user
- [ ] Login with credentials
- [ ] Logout clears session
- [ ] Re-login works with remembered email

### Permissions
- [ ] GPS request works
- [ ] GPS shows real coordinates
- [ ] Notifications permission granted
- [ ] Motion sensors activated
- [ ] Camera toggles work
- [ ] Microphone toggles work

### Risk Scoring  
- [ ] Risk score updates every 3 seconds
- [ ] Risk level changes based on location
- [ ] Risk level changes based on time (night = higher)
- [ ] SAFE, RISK, ALERT, DANGER levels visible

### Features
- [ ] Can add emergency contact
- [ ] Can view contacts list
- [ ] Can delete contact
- [ ] SOS button triggers alert
- [ ] Risk history shows chart
- [ ] Risk history shows statistics
- [ ] History entries timestamped correctly

### API Integration
- [ ] Register: POST /api/auth/register → 201
- [ ] Login: POST /api/auth/login → 200
- [ ] Monitor: POST /api/monitor/analyze → 200
- [ ] Contacts: POST /api/contacts/add → 201
- [ ] Contacts: GET /api/contacts/ → 200
- [ ] Contacts: DELETE /api/contacts/{id} → 200
- [ ] SOS: POST /api/sos/ → 201
- [ ] History: GET /api/history/ → 200

### Error Handling
- [ ] Invalid login shows error
- [ ] Duplicate email on register shows error
- [ ] Missing permissions handled gracefully
- [ ] Network errors show messages
- [ ] API errors display clearly

---

## Known Issues & Workarounds

| Issue | Symptom | Workaround |
|-------|---------|-----------|
| GPS Timeout | "GPS slow..." message | Click enable GPS again, usually fixes |
| Camera Permission | Permission dialog doesn't appear | Check browser settings, allow camera access |
| LocalStorage Full | App doesn't save session | Clear browser cache/cookies |
| Port 5000 Already Used | "EADDRINUSE" error | Kill process: `netstat -ano \| findstr :5000` |

---

## Development Tips

### View Network Requests
1. Open DevTools (F12)
2. Go to "Network" tab
3. Perform actions
4. See API calls with response codes

### View Risk Calculation Details
```javascript
// In browser console, check last risk analysis:
const session = JSON.parse(localStorage.getItem('safeher_auth'));
console.log('User:', session.email);
console.log('Auth Token:', session.token.substring(0, 20) + '...');
```

### Stop Backend
```bash
# In PowerShell:
Get-NetTCPConnection -LocalPort 5000 -State Listen | Select-Object -Expand OwningProcess | Stop-Process -Force
```

### Reset Database
```bash
cd backend
rm data/safeher.sqlite
npm start  # Recreates database
```

---

**Demo Complete! 🎉**

For viva presentation, this ~3-minute flow demonstrates:
- ✅ End-to-end authentication
- ✅ Permission management
- ✅ Real-time risk assessment
- ✅ Database persistence
- ✅ API integration
- ✅ Error handling
- ✅ Feature completeness


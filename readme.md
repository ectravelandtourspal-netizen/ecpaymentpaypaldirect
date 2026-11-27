# EC Travel and Tours - Backend Server

Optional backend server for advanced server-side features.

## Important

PayMongo checkout and payment status updates use this backend. Before sending a guest to
PayMongo checkout, the backend confirms that each booking row was saved to the Google
Apps Script Web App. The frontend and backend must use the same Google Apps Script
deployment and the backend must be configured with the deployed frontend origin.

## Setup

### 1. Install Dependencies
```bash
npm install
```

### 2. Environment Variables
Create a `.env` file in the backend directory:
```
TWILIO_ACCOUNT_SID=your_twilio_account_sid
TWILIO_AUTH_TOKEN=your_twilio_auth_token
TWILIO_WHATSAPP_NUMBER=+14155238886
PORT=3000
```

### 3. Run the Server

**Development mode (with auto-reload):**
```bash
npm run dev
```

**Production mode:**
```bash
npm start
```

The server will start on `http://localhost:3000`

## API Endpoints

### Health Check
```
GET /health
```
Returns server status.

### Save Booking
```
POST /save-booking
Content-Type: application/json

{
  "firstName": "Juan",
  "lastName": "Dela Cruz",
  "email": "guest@example.com",
  "travelDate": "2026-03-10",
  "package": "CORON - EL NIDO"
}
```

### Save PayMongo Booking Row
```
POST /api/paymongo/save-booking
Content-Type: application/json

{
  "firstName": "Juan",
  "lastName": "Dela Cruz",
  "paymongoTransactionId": "cs_...",
  "paymentStatus": "Pending"
}
```

The checkout flow calls this endpoint for each guest row and only redirects to
PayMongo after Google Apps Script confirms each save.

If the guest retries checkout with unchanged booking details while the sheet row
is still Pending, the existing row is reused with the new checkout ID. Changed
booking details create a new row. Prior checkout IDs are retained so delayed
payment webhooks can still be matched to the same booking.

In the `Bookings` sheet, the retry logic stores checkout ID history in column
AV and the booking fingerprint in column AW. The column mapping is implemented
in the Google Apps Script file, not in this Node.js server; this server forwards
the fingerprint and guest count to Apps Script and returns whether a row was
reused.

**Response:**
```json
{
  "success": true,
  "saved": true,
  "row": 5,
  "reused": true
}
```

## Notes

- Booking save uses the Google Apps Script Web App URL configured in `server.js`
- `/save-booking` forwards booking data to Apps Script with `action: 'save_booking'`
- All timestamps are in UTC
- Store secrets only in `.env` and never commit real credentials

## Troubleshooting

1. **"Missing Twilio Credentials"** - Ensure `.env` file is properly configured
2. **"Booking save failed"** - Verify the Apps Script Web App URL and deployment permissions
3. **"Missing required fields"** - Ensure `firstName`, `lastName`, and `email` are sent in request body

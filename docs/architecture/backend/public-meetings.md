---
title: Public Meetings Architecture
description: ''
published: true
audience: everyone
service_agent: disabled
copilot: disabled
sales_agent: disabled
---
# Public Meetings Architecture {#h_66cca527cb}

## 📊 Overview {#h_de6ed568ab}

The public meetings feature allows unauthenticated users to access specific meeting pages, enabling broader participation while maintaining security through optional passcode protection and server-side API authentication.

## 🏗 Architecture Components {#h_371bcabe6b}

### Public Meeting Routes {#h_180ae34850}

The system exposes public endpoints that bypass user authentication:

- **Public API Endpoint**: `/public/api/meetings/:id` - Returns meeting and project data
- **Frontend Route**: `/meetings/:id` - Displays the meeting page without authentication
- **Access Control**: Meeting visibility levels and optional passcode protection

### Controller Architecture {#h_5555aab174}

**Location**: `apps/lfx-one/src/server/controllers/public-meeting.controller.ts`

The public meeting controller handles:

1. **Request Validation**: Validates meeting IDs and parameters
2. **M2M Token Generation**: Creates server-side authentication tokens
3. **Data Fetching**: Retrieves meeting and project information
4. **Access Control**: Enforces visibility rules and passcode requirements
5. **Response Formatting**: Returns appropriate data based on meeting visibility

### Meeting Visibility Levels {#h_07d52cd21b}

The system supports different visibility configurations:

- **PUBLIC**: Fully accessible without authentication or passcode
- **PRIVATE**: Requires passcode for access, limited data exposure
- **RESTRICTED**: Not accessible through public endpoints (future)

## 🔐 Security Architecture {#h_c79f5af9d0}

### M2M Authentication for Backend Calls {#h_6b408b5b1d}

Public endpoints use machine-to-machine tokens for backend API authentication:

1. **Token Generation**: Server generates M2M token for each request
2. **Token Injection**: Bearer token added to internal API calls
3. **API Authentication**: Backend services receive authenticated requests
4. **User Transparency**: End users don’t need authentication

**Implementation**: `apps/lfx-one/src/server/utils/m2m-token.util.ts`

### Passcode Protection {#h_fa5892eef0}

For private meetings:

- **Passcode Validation**: Compares provided passcode with stored Zoom configuration
- **Limited Data Exposure**: Returns only essential project information when passcode-protected
- **Error Handling**: Returns authentication errors for invalid passcodes

## 📁 Frontend Implementation {#h_8865322f24}

### Public Meeting Component {#h_f2ad966b30}

**Location**: `apps/lfx-one/src/app/modules/meetings/meeting.component.ts`

The Angular component handles:

1. **Meeting Display**: Shows meeting details and join options
2. **Authentication Status**: Works for both authenticated and unauthenticated users
3. **Passcode Handling**: Manages passcode input for private meetings
4. **Registration Flow**: Handles meeting registration when required
5. **Error States**: Displays appropriate messages for access restrictions

### Route Configuration {#h_db2cabc62a}

The meeting routes are configured to allow public access:

```typescript
// apps/lfx-one/src/app/app.routes.ts
{
  path: 'meetings/:id',
  loadComponent: () => import('./modules/meetings/meeting.component').then(m => m.MeetingComponent),
}
```

## 🔄 Request Flow {#h_1753dd3a06}

```text
┌──────────────┐     ┌──────────────────┐     ┌─────────────────┐
│   Browser    │────▶│  Public Meeting  │────▶│   M2M Token     │
│              │     │   Controller     │     │   Generator     │
└──────────────┘     └──────────────────┘     └─────────────────┘
                              │                         │
                              │                         │
                              ▼                         ▼
                     ┌──────────────────┐     ┌─────────────────┐
                     │ Meeting Service  │◀────│  Auth Provider  │
                     │   (with M2M)     │     │ (Auth0/Authelia)│
                     └──────────────────┘     └─────────────────┘
                              │
                              ▼
                     ┌──────────────────┐
                     │   Backend API    │
                     │   (LFX Service)  │
                     └──────────────────┘
```

## 🔧 Configuration {#h_3a7aeb5c58}

### Environment Variables {#h_50b624db09}

The public meetings feature requires:

- **M2M Authentication**: M2M_AUTH_CLIENT_ID, M2M_AUTH_CLIENT_SECRET
- **API Configuration**: LFX_V2_SERVICE endpoint
- **Auth Provider**: M2M_AUTH_ISSUER_BASE_URL, M2M_AUTH_AUDIENCE

### Middleware Integration {#h_0801f14ff5}

The auth middleware allows public meeting routes to bypass user authentication:

**Location**: `apps/lfx-one/src/server/middleware/auth.middleware.ts`

- Uses `DEFAULT_ROUTE_CONFIG` with an explicit allowlist for public prefixes: `/public/api/meetings` (API) and SPA route `/meetings/:id`
- Bypasses only user–session auth for those allowlisted routes; server-to-server (M2M) calls still require auth
- Applies standard authentication to all other routes (avoid loose regexes like `/meeting.*`)

## 📊 Data Flow {#h_e781b3be2e}

### Public Meeting Request {#h_808f5b0479}

1. **User Access**: User navigates to `/meetings/:id`
2. **Route Analysis**: Auth middleware allows access with optional authentication
3. **Component Load**: Angular loads meeting component
4. **API Call**: Component requests meeting data from `/public/api/meetings/:id`
5. **M2M Auth**: Server generates M2M token for backend calls
6. **Data Fetch**: Controller retrieves meeting and project data
7. **Access Check**: Validates meeting visibility and passcode if required
8. **Response**: Returns appropriate data based on access level

### Response Structure {#h_d3f30426f9}

The API returns different data based on meeting visibility:

**Public Meetings**:

- Full meeting details
- Complete project information
- Registration options
- Join meeting capabilities

**Private Meetings (with passcode)**:

- Full meeting details after validation
- Limited project information (name, slug, logo)
- Registration restricted based on configuration

## 🎯 Use Cases {#h_00ebad8f0b}

### Supported Scenarios {#h_a8681f21ee}

1. **Open Community Meetings**: Public meetings accessible to everyone
2. **Protected Meetings**: Private meetings with passcode sharing
3. **Meeting Discovery**: Users can access meeting details without account
4. **Quick Join**: Direct meeting access without authentication overhead
5. **SEO Benefits**: Public meeting pages indexed by search engines

### Limitations {#h_69a70c0690}

- **No User Tracking**: Cannot track individual attendees without authentication
- **Limited Personalization**: No user-specific features for public access
- **Registration Constraints**: Some registration types may require authentication

## 🔒 Security Considerations {#h_14cafc3a6e}

1. **Data Exposure**: Only non-sensitive meeting data exposed publicly
2. **Rate Limiting**: Public endpoints protected against abuse
3. **Input Validation**: Strict validation of meeting IDs and parameters
4. **Passcode Security**: Passcodes validated server-side only
5. **M2M Token Scope**: Limited permissions for public endpoint tokens

## 📄 Related Documentation {#h_fd8df4cd29}

- **[Public Meeting Join Page](../frontend/public-meeting-join.md)** — Frontend component architecture, join flows, attachment/member gating, and guest-join form behavior.

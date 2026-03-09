# JWT Authentication System - Usage Guide

## Overview

Complete JWT authentication system for the POS application with:
- User registration (Admin only)
- Login with JWT tokens
- Password hashing (bcrypt)
- Role-based access control (RBAC)
- Protected routes

---

## API Endpoints

### 1. Login

**POST** `/api/auth/login`

**Request Body:**
```json
{
  "email": "admin@example.com",
  "password": "password123"
}
```

**Response:**
```json
{
  "access_token": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9...",
  "user": {
    "id": "uuid",
    "email": "admin@example.com",
    "name": "Admin User",
    "role": "ADMIN"
  }
}
```

---

### 2. Register User (Protected - Admin Only)

**POST** `/api/auth/register`

**Headers:**
```
Authorization: Bearer <access_token>
```

**Request Body:**
```json
{
  "email": "cashier@example.com",
  "password": "password123",
  "name": "John Cashier",
  "role": "CASHIER"
}
```

**Response:**
```json
{
  "message": "User registered successfully",
  "user": {
    "id": "uuid",
    "email": "cashier@example.com",
    "name": "John Cashier",
    "role": "CASHIER",
    "isActive": true,
    "createdAt": "2026-03-10T00:00:00.000Z"
  }
}
```

---

### 3. Get Current User Profile

**GET** `/api/auth/me`

**Headers:**
```
Authorization: Bearer <access_token>
```

**Response:**
```json
{
  "user": {
    "id": "uuid",
    "email": "admin@example.com",
    "name": "Admin User",
    "role": "ADMIN",
    "isActive": true
  }
}
```

---

## Using Authentication in Controllers

### Protect Routes with JWT

```typescript
import { Controller, Get, UseGuards } from '@nestjs/common';
import { JwtAuthGuard } from '../common/guards/jwt-auth.guard';

@Controller('products')
export class ProductsController {
  @Get()
  @UseGuards(JwtAuthGuard)  // Require authentication
  findAll() {
    return 'This route is protected';
  }
}
```

### Role-Based Access Control

```typescript
import { Controller, Post, UseGuards } from '@nestjs/common';
import { JwtAuthGuard } from '../common/guards/jwt-auth.guard';
import { RolesGuard } from '../common/guards/roles.guard';
import { Roles } from '../common/decorators/roles.decorator';
import { Role } from '../common/enums/role.enum';

@Controller('products')
export class ProductsController {
  @Post()
  @UseGuards(JwtAuthGuard, RolesGuard)  // Both guards required
  @Roles(Role.ADMIN, Role.MANAGER)      // Only ADMIN or MANAGER
  create() {
    return 'Only admins and managers can create products';
  }
}
```

### Get Current User

```typescript
import { Controller, Get, UseGuards } from '@nestjs/common';
import { JwtAuthGuard } from '../common/guards/jwt-auth.guard';
import { CurrentUser } from '../common/decorators/current-user.decorator';

@Controller('transactions')
export class TransactionsController {
  @Get('my-transactions')
  @UseGuards(JwtAuthGuard)
  getMyTransactions(@CurrentUser() user: any) {
    console.log('Current user:', user);
    // User object contains: id, email, name, role, isActive
    return `Transactions for ${user.email}`;
  }
}
```

---

## Roles

Three roles are available:

- **ADMIN** - Full access to everything
- **MANAGER** - Manage catalog, employees, view reports
- **CASHIER** - Create transactions, view products

Defined in: `src/common/enums/role.enum.ts`

---

## Guards

### JwtAuthGuard
Validates JWT token and attaches user to request.

**Location:** `src/common/guards/jwt-auth.guard.ts`

### RolesGuard
Checks if user has required role(s).

**Location:** `src/common/guards/roles.guard.ts`

---

## Decorators

### @Roles(...roles)
Specify required roles for a route.

```typescript
@Roles(Role.ADMIN)
@Roles(Role.ADMIN, Role.MANAGER)  // Multiple roles (OR logic)
```

### @CurrentUser()
Get the current authenticated user.

```typescript
@Get('profile')
@UseGuards(JwtAuthGuard)
getProfile(@CurrentUser() user: any) {
  return user;
}
```

---

## Environment Variables

Add to your `.env` file:

```env
JWT_SECRET="your-super-secret-jwt-key-change-in-production"
JWT_EXPIRATION="1h"
```

---

## Security Features

✅ **Password Hashing** - bcrypt with 10 rounds
✅ **JWT Tokens** - Signed tokens with expiration
✅ **Role-Based Access** - Three-tier role system
✅ **Account Status** - Inactive users cannot login
✅ **Email Uniqueness** - Prevents duplicate accounts
✅ **Validation** - DTO validation with class-validator

---

## Testing with cURL

### Login
```bash
curl -X POST http://localhost:3000/api/auth/login \
  -H "Content-Type: application/json" \
  -d '{"email":"admin@example.com","password":"password123"}'
```

### Get Profile
```bash
curl -X GET http://localhost:3000/api/auth/me \
  -H "Authorization: Bearer YOUR_TOKEN_HERE"
```

### Register New User (Admin only)
```bash
curl -X POST http://localhost:3000/api/auth/register \
  -H "Content-Type: application/json" \
  -H "Authorization: Bearer YOUR_ADMIN_TOKEN" \
  -d '{
    "email":"cashier@example.com",
    "password":"password123",
    "name":"John Doe",
    "role":"CASHIER"
  }'
```

---

## Common Errors

### 401 Unauthorized
- Invalid or expired token
- User account is inactive
- Wrong email/password

### 403 Forbidden
- User doesn't have required role

### 409 Conflict
- Email already registered

---

## Next Steps

1. Run database migration: `yarn prisma migrate dev`
2. Create first admin user manually in database
3. Start the server: `yarn start:dev`
4. Test login endpoint
5. Use returned token for protected routes

---

## File Structure

```
src/
├── auth/
│   ├── strategies/
│   │   └── jwt.strategy.ts          # JWT validation strategy
│   ├── dto/
│   │   ├── login.dto.ts             # Login request DTO
│   │   └── register.dto.ts          # Register request DTO
│   ├── auth.controller.ts           # Auth endpoints
│   ├── auth.service.ts              # Auth business logic
│   └── auth.module.ts               # Auth module config
├── common/
│   ├── decorators/
│   │   ├── roles.decorator.ts       # @Roles decorator
│   │   └── current-user.decorator.ts # @CurrentUser decorator
│   ├── guards/
│   │   ├── jwt-auth.guard.ts        # JWT authentication guard
│   │   └── roles.guard.ts           # Role authorization guard
│   └── enums/
│       └── role.enum.ts             # Role definitions
└── prisma/
    ├── prisma.service.ts            # Database service
    └── prisma.module.ts             # Global DB module
```

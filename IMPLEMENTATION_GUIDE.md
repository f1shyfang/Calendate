# CalenDate - Implementation Guide

## 📋 Overview
This guide provides step-by-step instructions to build the CalenDate booking service from scratch.

---

## Phase 1: Project Foundation (Week 1)

### 1.1 Initialize Frontend
```bash
npm create vite@latest frontend -- --template react-ts
cd frontend
npm install react-router-dom @tanstack/react-query axios zustand
npm install tailwindcss postcss autoprefixer framer-motion
npm install react-hook-form zod @hookform/resolvers date-fns
npm install lucide-react clsx tailwind-merge
npm install @radix-ui/react-dialog @radix-ui/react-dropdown-menu
npx tailwindcss init -p
```

### 1.2 Initialize Backend
```bash
mkdir backend && cd backend
npm init -y
npm install express cors dotenv @prisma/client bcryptjs jsonwebtoken
npm install express-validator express-rate-limit nodemailer stripe
npm install -D typescript @types/node @types/express prisma ts-node nodemon
npx tsc --init
npx prisma init
```

### 1.3 Configure Tailwind (tailwind.config.js)
```javascript
export default {
  content: ['./index.html', './src/**/*.{js,ts,jsx,tsx}'],
  theme: {
    extend: {
      colors: {
        primary: { 50: '#FFF5F7', 500: '#FF6B9D', 700: '#C44569' },
        coral: '#FFA07A',
        mint: '#98D8C8',
      },
      animation: {
        'fade-in': 'fadeIn 0.3s ease-in-out',
        'slide-up': 'slideUp 0.4s ease-out',
      },
    },
  },
}
```

### 1.4 Setup Environment Variables
**Backend .env:**
```env
DATABASE_URL="postgresql://user:password@localhost:5432/calendate"
JWT_SECRET="your-secret-key"
PORT=5000
FRONTEND_URL="http://localhost:5173"
```

**Frontend .env:**
```env
VITE_API_URL="http://localhost:5000/api"
```

---

## Phase 2: Database Setup (Week 1)

### 2.1 Define Prisma Schema (prisma/schema.prisma)
```prisma
model User {
  id        String   @id @default(uuid())
  email     String   @unique
  password  String
  name      String
  role      UserRole @default(CUSTOMER)
  bookings  Booking[]
  services  Service[]
}

model Service {
  id          String    @id @default(uuid())
  name        String
  description String
  duration    Int
  price       Float
  providerId  String
  provider    User      @relation(fields: [providerId], references: [id])
  bookings    Booking[]
}

model Booking {
  id        String        @id @default(uuid())
  userId    String
  serviceId String
  date      DateTime
  startTime String
  status    BookingStatus @default(PENDING)
  user      User          @relation(fields: [userId], references: [id])
  service   Service       @relation(fields: [serviceId], references: [id])
}

enum UserRole { CUSTOMER PROVIDER ADMIN }
enum BookingStatus { PENDING CONFIRMED CANCELLED }
```

### 2.2 Run Migrations
```bash
npx prisma migrate dev --name init
npx prisma generate
```

---

## Phase 3: Authentication (Week 1-2)

### 3.1 Create Auth Middleware (backend/src/middleware/auth.ts)
```typescript
import jwt from 'jsonwebtoken';

export const authenticate = (req, res, next) => {
  const token = req.headers.authorization?.split(' ')[1];
  if (!token) return res.status(401).json({ error: 'Auth required' });
  
  const decoded = jwt.verify(token, process.env.JWT_SECRET);
  req.userId = decoded.userId;
  next();
};
```

### 3.2 Create Auth Routes (backend/src/routes/auth.ts)
```typescript
import express from 'express';
import bcrypt from 'bcryptjs';
import jwt from 'jsonwebtoken';
import { PrismaClient } from '@prisma/client';

const router = express.Router();
const prisma = new PrismaClient();

router.post('/register', async (req, res) => {
  const { email, password, name } = req.body;
  const hashedPassword = await bcrypt.hash(password, 10);
  const user = await prisma.user.create({
    data: { email, password: hashedPassword, name },
  });
  const token = jwt.sign({ userId: user.id }, process.env.JWT_SECRET);
  res.json({ user, token });
});

router.post('/login', async (req, res) => {
  const { email, password } = req.body;
  const user = await prisma.user.findUnique({ where: { email } });
  if (!user || !await bcrypt.compare(password, user.password)) {
    return res.status(401).json({ error: 'Invalid credentials' });
  }
  const token = jwt.sign({ userId: user.id }, process.env.JWT_SECRET);
  res.json({ user, token });
});

export default router;
```

### 3.3 Create Auth Store (frontend/src/store/authStore.ts)
```typescript
import { create } from 'zustand';
import axios from 'axios';

const API_URL = import.meta.env.VITE_API_URL;

export const useAuthStore = create((set) => ({
  user: null,
  token: localStorage.getItem('token'),
  
  login: async (email, password) => {
    const { data } = await axios.post(`${API_URL}/auth/login`, { email, password });
    localStorage.setItem('token', data.token);
    set({ user: data.user, token: data.token });
  },
  
  logout: () => {
    localStorage.removeItem('token');
    set({ user: null, token: null });
  },
}));
```

---

## Phase 4: Core UI Components (Week 2)

### 4.1 Button Component (src/components/ui/Button.tsx)
```typescript
import { motion } from 'framer-motion';

export const Button = ({ children, variant = 'primary', ...props }) => (
  <motion.button
    whileHover={{ scale: 1.02 }}
    whileTap={{ scale: 0.98 }}
    className={`px-6 py-3 rounded-xl font-medium ${
      variant === 'primary' 
        ? 'bg-gradient-to-r from-primary-500 to-primary-700 text-white'
        : 'border-2 border-primary-500 text-primary-600'
    }`}
    {...props}
  >
    {children}
  </motion.button>
);
```

### 4.2 Card Component (src/components/ui/Card.tsx)
```typescript
import { motion } from 'framer-motion';

export const Card = ({ children, hover = true }) => (
  <motion.div
    whileHover={hover ? { y: -4, boxShadow: '0 20px 25px -5px rgba(0,0,0,0.1)' } : {}}
    className="bg-white rounded-2xl shadow-md p-6"
  >
    {children}
  </motion.div>
);
```

### 4.3 Modal Component (src/components/ui/Modal.tsx)
```typescript
import { motion, AnimatePresence } from 'framer-motion';
import { X } from 'lucide-react';

export const Modal = ({ isOpen, onClose, title, children }) => (
  <AnimatePresence>
    {isOpen && (
      <>
        <motion.div
          initial={{ opacity: 0 }}
          animate={{ opacity: 1 }}
          exit={{ opacity: 0 }}
          className="fixed inset-0 bg-black/50 z-40"
          onClick={onClose}
        />
        <motion.div
          initial={{ scale: 0.95, opacity: 0 }}
          animate={{ scale: 1, opacity: 1 }}
          exit={{ scale: 0.95, opacity: 0 }}
          className="fixed inset-0 z-50 flex items-center justify-center p-4"
        >
          <div className="bg-white rounded-2xl max-w-md w-full p-6">
            <div className="flex justify-between items-center mb-4">
              <h2 className="text-2xl font-bold">{title}</h2>
              <button onClick={onClose}><X /></button>
            </div>
            {children}
          </div>
        </motion.div>
      </>
    )}
  </AnimatePresence>
);
```

---

## Phase 5: Calendar & Booking (Week 2-3)

### 5.1 Install Calendar Library
```bash
npm install react-day-picker
```

### 5.2 Date Picker Component (src/components/calendar/DatePicker.tsx)
```typescript
import { DayPicker } from 'react-day-picker';
import { motion } from 'framer-motion';
import { format } from 'date-fns';
import 'react-day-picker/dist/style.css';

export const DatePicker = ({ selectedDate, onDateSelect }) => (
  <motion.div
    initial={{ opacity: 0, y: 20 }}
    animate={{ opacity: 1, y: 0 }}
    className="bg-white rounded-2xl shadow-lg p-6"
  >
    <DayPicker
      mode="single"
      selected={selectedDate}
      onSelect={onDateSelect}
      disabled={{ before: new Date() }}
    />
    {selectedDate && (
      <div className="mt-4 text-center text-primary-700 font-medium">
        {format(selectedDate, 'EEEE, MMMM d, yyyy')}
      </div>
    )}
  </motion.div>
);
```

### 5.3 Time Slot Picker (src/components/calendar/TimeSlotPicker.tsx)
```typescript
import { motion } from 'framer-motion';

export const TimeSlotPicker = ({ slots, selectedTime, onTimeSelect }) => (
  <div className="grid grid-cols-3 gap-3">
    {slots.map((slot) => (
      <motion.button
        key={slot.time}
        whileHover={{ scale: 1.05 }}
        whileTap={{ scale: 0.95 }}
        onClick={() => onTimeSelect(slot.time)}
        disabled={!slot.available}
        className={`p-3 rounded-xl font-medium ${
          selectedTime === slot.time
            ? 'bg-primary-500 text-white'
            : slot.available
            ? 'bg-gray-100 hover:bg-primary-50'
            : 'bg-gray-50 text-gray-300 cursor-not-allowed'
        }`}
      >
        {slot.time}
      </motion.button>
    ))}
  </div>
);
```

### 5.4 Booking Flow Component (src/components/booking/BookingFlow.tsx)
```typescript
import { useState } from 'react';
import { DatePicker } from '../calendar/DatePicker';
import { TimeSlotPicker } from '../calendar/TimeSlotPicker';
import { Button } from '../ui/Button';

export const BookingFlow = ({ service }) => {
  const [step, setStep] = useState(1);
  const [selectedDate, setSelectedDate] = useState();
  const [selectedTime, setSelectedTime] = useState();

  const handleBooking = async () => {
    // API call to create booking
    const response = await fetch(`${API_URL}/bookings`, {
      method: 'POST',
      headers: { 'Content-Type': 'application/json' },
      body: JSON.stringify({
        serviceId: service.id,
        date: selectedDate,
        startTime: selectedTime,
      }),
    });
    // Handle success
  };

  return (
    <div className="max-w-2xl mx-auto p-6">
      {step === 1 && (
        <>
          <h2 className="text-2xl font-bold mb-6">Select a Date</h2>
          <DatePicker selectedDate={selectedDate} onDateSelect={setSelectedDate} />
          <Button onClick={() => setStep(2)} disabled={!selectedDate} className="mt-6 w-full">
            Continue
          </Button>
        </>
      )}
      
      {step === 2 && (
        <>
          <h2 className="text-2xl font-bold mb-6">Select a Time</h2>
          <TimeSlotPicker
            slots={timeSlots}
            selectedTime={selectedTime}
            onTimeSelect={setSelectedTime}
          />
          <Button onClick={handleBooking} disabled={!selectedTime} className="mt-6 w-full">
            Confirm Booking
          </Button>
        </>
      )}
    </div>
  );
};
```

---

## Phase 6: Animations (Week 3-4)

### 6.1 Page Transitions (src/components/animations/PageTransition.tsx)
```typescript
import { motion } from 'framer-motion';

export const PageTransition = ({ children }) => (
  <motion.div
    initial={{ opacity: 0, x: 20 }}
    animate={{ opacity: 1, x: 0 }}
    exit={{ opacity: 0, x: -20 }}
    transition={{ duration: 0.3 }}
  >
    {children}
  </motion.div>
);
```

### 6.2 Confetti Animation (src/components/animations/Confetti.tsx)
```typescript
import { useEffect } from 'react';
import confetti from 'canvas-confetti';

export const Confetti = () => {
  useEffect(() => {
    confetti({
      particleCount: 100,
      spread: 70,
      origin: { y: 0.6 },
    });
  }, []);
  return null;
};
```

### 6.3 Loading Skeleton (src/components/animations/Skeleton.tsx)
```typescript
export const Skeleton = ({ className }) => (
  <div className={`animate-pulse bg-gray-200 rounded ${className}`} />
);
```

---

## Phase 7: Service Management (Week 3)

### 7.1 Service Routes (backend/src/routes/service.ts)
```typescript
router.get('/services', async (req, res) => {
  const services = await prisma.service.findMany({
    include: { provider: { select: { name: true } } },
  });
  res.json(services);
});

router.get('/services/:id', async (req, res) => {
  const service = await prisma.service.findUnique({
    where: { id: req.params.id },
    include: { provider: true },
  });
  res.json(service);
});
```

### 7.2 Service List Page (src/pages/services/ServiceList.tsx)
```typescript
import { useQuery } from '@tanstack/react-query';
import { Card } from '../../components/ui/Card';

export const ServiceList = () => {
  const { data: services } = useQuery({
    queryKey: ['services'],
    queryFn: () => fetch(`${API_URL}/services`).then(r => r.json()),
  });

  return (
    <div className="grid grid-cols-1 md:grid-cols-3 gap-6 p-6">
      {services?.map(service => (
        <Card key={service.id} hover>
          <img src={service.image} className="w-full h-48 object-cover rounded-lg mb-4" />
          <h3 className="text-xl font-bold">{service.name}</h3>
          <p className="text-gray-600 mt-2">{service.description}</p>
          <div className="flex justify-between items-center mt-4">
            <span className="text-2xl font-bold text-primary-600">${service.price}</span>
            <Button onClick={() => navigate(`/booking/${service.id}`)}>Book Now</Button>
          </div>
        </Card>
      ))}
    </div>
  );
};
```

---

## Phase 8: Booking Management (Week 4)

### 8.1 Booking Routes (backend/src/routes/booking.ts)
```typescript
router.post('/bookings', authenticate, async (req, res) => {
  const { serviceId, date, startTime } = req.body;
  const booking = await prisma.booking.create({
    data: {
      userId: req.userId,
      serviceId,
      date: new Date(date),
      startTime,
      status: 'PENDING',
    },
  });
  res.json(booking);
});

router.get('/bookings', authenticate, async (req, res) => {
  const bookings = await prisma.booking.findMany({
    where: { userId: req.userId },
    include: { service: true },
  });
  res.json(bookings);
});
```

### 8.2 User Dashboard (src/pages/dashboard/Dashboard.tsx)
```typescript
export const Dashboard = () => {
  const { data: bookings } = useQuery({
    queryKey: ['bookings'],
    queryFn: () => fetch(`${API_URL}/bookings`, {
      headers: { Authorization: `Bearer ${token}` },
    }).then(r => r.json()),
  });

  return (
    <div className="p-6">
      <h1 className="text-3xl font-bold mb-6">My Bookings</h1>
      <div className="space-y-4">
        {bookings?.map(booking => (
          <Card key={booking.id}>
            <div className="flex justify-between items-center">
              <div>
                <h3 className="font-bold">{booking.service.name}</h3>
                <p className="text-gray-600">{format(new Date(booking.date), 'PPP')}</p>
                <p className="text-sm text-gray-500">{booking.startTime}</p>
              </div>
              <span className={`px-3 py-1 rounded-full text-sm ${
                booking.status === 'CONFIRMED' ? 'bg-green-100 text-green-700' : 'bg-yellow-100 text-yellow-700'
              }`}>
                {booking.status}
              </span>
            </div>
          </Card>
        ))}
      </div>
    </div>
  );
};
```

---

## Phase 9: Notifications (Week 5)

### 9.1 Email Service (backend/src/services/email.ts)
```typescript
import nodemailer from 'nodemailer';

const transporter = nodemailer.createTransport({
  host: process.env.SMTP_HOST,
  port: process.env.SMTP_PORT,
  auth: {
    user: process.env.SMTP_USER,
    pass: process.env.SMTP_PASS,
  },
});

export const sendBookingConfirmation = async (booking, user) => {
  await transporter.sendMail({
    from: process.env.SMTP_USER,
    to: user.email,
    subject: 'Booking Confirmation',
    html: `<h1>Your booking is confirmed!</h1>
           <p>Date: ${booking.date}</p>
           <p>Time: ${booking.startTime}</p>`,
  });
};
```

---

## Phase 10: Payment Integration (Week 5-6)

### 10.1 Stripe Setup
```bash
npm install @stripe/stripe-js @stripe/react-stripe-js
```

### 10.2 Payment Component (src/components/payment/PaymentForm.tsx)
```typescript
import { CardElement, useStripe, useElements } from '@stripe/react-stripe-js';

export const PaymentForm = ({ amount, onSuccess }) => {
  const stripe = useStripe();
  const elements = useElements();

  const handleSubmit = async (e) => {
    e.preventDefault();
    const { error, paymentMethod } = await stripe.createPaymentMethod({
      type: 'card',
      card: elements.getElement(CardElement),
    });
    
    if (!error) {
      // Send paymentMethod.id to backend
      onSuccess(paymentMethod.id);
    }
  };

  return (
    <form onSubmit={handleSubmit}>
      <CardElement className="p-4 border rounded-xl" />
      <Button type="submit" className="mt-4 w-full">
        Pay ${amount}
      </Button>
    </form>
  );
};
```

---

## Phase 11: Testing (Week 6-7)

### 11.1 Setup Testing
```bash
npm install -D vitest @testing-library/react @testing-library/jest-dom
```

### 11.2 Component Tests (src/components/__tests__/Button.test.tsx)
```typescript
import { render, screen } from '@testing-library/react';
import { Button } from '../ui/Button';

test('renders button with text', () => {
  render(<Button>Click me</Button>);
  expect(screen.getByText('Click me')).toBeInTheDocument();
});
```

### 11.3 API Tests (backend/src/__tests__/auth.test.ts)
```typescript
import request from 'supertest';
import app from '../index';

describe('Auth API', () => {
  test('POST /auth/register creates user', async () => {
    const res = await request(app)
      .post('/api/auth/register')
      .send({ email: 'test@test.com', password: 'password', name: 'Test' });
    expect(res.status).toBe(201);
    expect(res.body.token).toBeDefined();
  });
});
```

---

## Phase 12: Deployment (Week 7-8)

### 12.1 Build Frontend
```bash
npm run build
```

### 12.2 Deploy to Vercel
```bash
npm install -g vercel
vercel --prod
```

### 12.3 Deploy Backend to Railway
1. Create Railway account
2. Connect GitHub repo
3. Add environment variables
4. Deploy

### 12.4 Setup Database
1. Create PostgreSQL instance on Railway
2. Update DATABASE_URL
3. Run migrations: `npx prisma migrate deploy`

---

## Phase 13: Post-Launch (Week 8+)

### 13.1 Monitoring
- Setup Sentry for error tracking
- Configure analytics (PostHog/Mixpanel)
- Monitor performance metrics

### 13.2 Optimization
- Implement caching (Redis)
- Optimize images (CDN)
- Add service worker for PWA

### 13.3 Feature Additions
- Recurring bookings
- Group bookings
- Reviews and ratings
- Advanced search/filters
- Mobile app

---

## 🎯 Quick Start Checklist

- [ ] Initialize frontend and backend projects
- [ ] Setup database with Prisma
- [ ] Implement authentication
- [ ] Create core UI components
- [ ] Build calendar and booking flow
- [ ] Add animations with Framer Motion
- [ ] Implement service management
- [ ] Add booking management
- [ ] Setup email notifications
- [ ] Integrate payment processing
- [ ] Write tests
- [ ] Deploy to production
- [ ] Monitor and optimize

---

## 📚 Key Resources

- **React**: https://react.dev
- **Framer Motion**: https://www.framer.com/motion
- **Prisma**: https://www.prisma.io
- **Tailwind CSS**: https://tailwindcss.com
- **Stripe**: https://stripe.com/docs

---

## 🚀 Success Metrics

- Booking completion rate > 80%
- Page load time < 2s
- Mobile responsive on all devices
- 60fps animations
- Zero critical bugs

Good luck building CalenDate! 🎉

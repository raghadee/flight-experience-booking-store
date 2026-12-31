# Flight Experience Booking Platform with Online Store

> Portfolio documentation only. The source code is proprietary and is not published. Client names, data and configuration are intentionally omitted.

## 1. Project Overview

A Laravel platform for a flight and air-adventure business: experience and package booking, training courses, private experiences, an online store, and a content website, with API and admin dashboard.

## 2. Business Purpose

Manage capacity-limited flight bookings and sell related products in one system.

## 3. Main Features

- Package booking with extra services
- Calendar with shifts, sun schedules, night flights and exceptions
- Private experience bookings with temporary holds that expire automatically
- Online payment with Sadad
- Store with categories, product options, orders, coupons, offers and delivery costs
- Courses, blogs, gallery, partners and FAQ content
- Booking e-mails and Excel customer history export

## 4. Technical Architecture

- Laravel application with website, dashboard and REST API
- Service layer for availability, booking status and calendar
- Self-contained private-experience sub-system with its own routes
- Queued e-mail delivery and scheduled clean-up command

## 5. Technologies Used

PHP, Laravel, Sanctum, role and permission management, Yajra DataTables, Laravel Excel, queues, Alpine.js, Tailwind CSS, Vite, MySQL

## 6. Backend Responsibilities

- Availability and capacity rules
- Booking status history and change detection
- Payment flow and store order processing
- REST API

## 7. Frontend Responsibilities

- Blade, Tailwind CSS and Alpine.js interfaces, Arabic and English

## 8. Admin Dashboard

- Bookings, calendar, availability, packages and courses
- Store catalogue, orders and coupons
- Content, users and roles

## 9. API Integration

- REST API for booking and store clients
- Sadad payment gateway

## 10. Key Technical Challenges & Solutions

| Challenge | Solution |
|---|---|
| Availability depends on time of day and exceptions | Dedicated calendar and availability services |
| Unpaid reservations blocking capacity | Expiring holds released by a scheduled command |
| Overbooking risk | Transactions with row locking |

## 11. My Role & Responsibilities

Full-stack developer:

- Backend design and implementation in Laravel
- Database modelling
- Admin dashboard development
- Frontend implementation and integration

## 12. Key Engineering Achievements

- Booking and e-commerce in one platform
- Traceable booking lifecycle with status history
- Bilingual interface

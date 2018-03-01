# Database Schema

## Users

| Column Name | Data Type | Details
| ----------------- | -----|-
| id | integer | primary key, not null
| first_name | string | not null
| last_name | string | not null
| email | string | not null, unique, indexed
| password_digest | string | not null
| session_token | string | not null, unique, indexed
| created_at | datetime | not null
| updated_at | datetime | not null

## Restaurants

| Column Name | Data Type | Details
| ----------------- | -----|-
| id | integer | primary key, not null
| name | string | not null, unique
| address | string | not null
| phone | string | not null
| img_url | string | not null
| cuisine | string | not null
| rating | float | not null
| delivery_minimum | float | not null
| delivery_fee | float | not null
| created_at | datetime | not null
| updated_at | datetime | not null


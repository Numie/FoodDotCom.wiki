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
| open_time | time | not null
| close_time | time | not null
| created_at | datetime | not null
| updated_at | datetime | not null

## Menu Sections

| Column Name | Data Type | Details
| ----------------- | -----|-
| id | integer | primary key, not null
| restaurant_id | integer | not null, indexed
| name | string | not null
| description | string |
| open_time | time | not null
| close_time | time | not null
| created_at | datetime | not null
| updated_at | datetime | not null

## Menu Items

| Column Name | Data Type | Details
| ----------------- | -----|-
| id | integer | primary key, not null
| restaurant_id | integer | not null, indexed
| menu_section_id | integer | not null
| name | string | not null
| description | string |
| price | float | not null
| created_at | datetime | not null
| updated_at | datetime | not null

## Item Option Sections 

| Column Name | Data Type | Details
| ----------------- | -----|-
| id | integer | primary key, not null
| item_id | integer | not null, indexed
| name | string | not null
| description | string |
| required | boolean | inclusion in [true, false]
| min_allowed | integer | not null
| max_allowed | integer | not null
| created_at | datetime | not null
| updated_at | datetime | not null

## Item Options 

| Column Name | Data Type | Details
| ----------------- | -----|-
| id | integer | primary key, not null
| item_id | integer | not null, indexed
| item_option_section_id | integer | not null
| name | string | not null
| description | string |
| price | float |
| created_at | datetime | not null
| updated_at | datetime | not null



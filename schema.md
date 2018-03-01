# Database Schema

## users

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

## restaurants

| Column Name | Data Type | Details
| ----------------- | -----|-
| id | integer | primary key, not null
| name | string | not null, unique
| address | string | not null
| phone | string | not null
| img_url | string | not null
| cuisine | string | not null
| num_ratings | integer | not null, default: 0
| sum_ratings | integer | not null, default: 0
| delivery_minimum | float | not null
| delivery_fee | float | not null, default: 0
| open_time | time | not null
| close_time | time | not null
| created_at | datetime | not null
| updated_at | datetime | not null

## menu_sections

| Column Name | Data Type | Details
| ----------------- | -----|-
| id | integer | primary key, not null
| restaurant_id | integer | not null, indexed, foreign_key
| name | string | not null
| description | string |
| open_time | time | not null
| close_time | time | not null
| created_at | datetime | not null
| updated_at | datetime | not null

## menu_items

| Column Name | Data Type | Details
| ----------------- | -----|-
| id | integer | primary key, not null
| restaurant_id | integer | not null, indexed, foreign_key
| menu_section_id | integer | not null, foreign_key
| name | string | not null
| description | string |
| price | float | not null
| created_at | datetime | not null
| updated_at | datetime | not null

## item_option_sections 

| Column Name | Data Type | Details
| ----------------- | -----|-
| id | integer | primary key, not null
| item_id | integer | not null, indexed, foreign_key
| name | string | not null
| description | string |
| required | boolean | inclusion in [true, false], default: false
| min_allowed | integer | not null
| max_allowed | integer | not null
| created_at | datetime | not null
| updated_at | datetime | not null

## item_options 

| Column Name | Data Type | Details
| ----------------- | -----|-
| id | integer | primary key, not null
| item_id | integer | not null, indexed, foreign_key
| item_option_section_id | integer | not null, foreign_key
| name | string | not null
| description | string |
| price | float | not null, default: 0
| created_at | datetime | not null
| updated_at | datetime | not null

## orders 

| Column Name | Data Type | Details
| ----------------- | -----|-
| id | integer | primary key, not null
| user_id | integer | not null, indexed, foreign_key
| restaurant_id | integer | not null, indexed, foreign_key
| subtotal | float | not null
| tax | float | not null
| tip | float |
| delivery fee | float | not null, default: 0
| total | float | not null
| special_instructions | string |
| created_at | datetime | not null
| updated_at | datetime | not null

## order_items (join table)

| Column Name | Data Type | Details
| ----------------- | -----|-
| id | integer | primary key, not null
| order_id | integer | not null, indexed, foreign_key
| item_id | integer | not null, indexed, foreign_key
| quantity | integer | not null
| item_instructions | string |
| created_at | datetime | not null
| updated_at | datetime | not null

## reviews

| Column Name | Data Type | Details
| ----------------- | -----|-
| id | integer | primary key, not null
| user_id | integer | not null, indexed, foreign_key
| restaurant_id | integer | not null, indexed, foreign_key
| rating | integer | not null
| review | string | not null
| created_at | datetime | not null
| updated_at | datetime | not null
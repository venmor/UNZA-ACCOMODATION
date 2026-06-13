# Payments and Escrow - ERD Additions

## escrow_ledger

| id | UUID PK |
| reservation_id | UUID FK |
| escrow_transaction_id | UUID FK |
| event_type | VARCHAR(100) |
| amount | DECIMAL(12,2) |
| created_at | TIMESTAMP |

---

## revenue_events

| id | UUID PK |
| reservation_id | UUID FK NULL |
| revenue_type | VARCHAR(100) |
| amount | DECIMAL(12,2) |
| recognized_at | TIMESTAMP |

---

## system_settings

| id | UUID PK |
| reservation_deposit_percentage | DECIMAL(5,2) |
| reservation_deposit_minimum | DECIMAL(12,2) |
| reservation_deposit_maximum | DECIMAL(12,2) |
| securing_fee_percentage | DECIMAL(5,2) |
| securing_fee_maximum | DECIMAL(12,2) |
| reservation_offer_expiry_hours | INTEGER |
| move_in_confirmation_timeout_hours | INTEGER |
| created_at | TIMESTAMP |
| updated_at | TIMESTAMP |


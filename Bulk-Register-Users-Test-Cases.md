# Bulk User Registration Test Cases

## Overview
This document outlines comprehensive test cases for the `/user/bulk/register` endpoint that allows registering multiple users with their wallet addresses in a single API call.

## Endpoint Details
- **URL**: `POST /user/bulk/register`
- **Purpose**: Register multiple users along with their corresponding wallet addresses
- **Max Users**: 20 users per request
- **Transaction**: Atomic operation (all succeed or all fail)

## Test Categories

### 1. Positive Test Cases

#### 1.1 Basic Functionality
| Test Case | Description | Expected Result |
|-----------|-------------|-----------------|
| TC001 | Register 2 users with all wallet types (EVM, BTC, SVM, TVM) | 201 Created, users registered successfully |
| TC002 | Register 1 user with only EVM address | 201 Created, user registered with EVM address |
| TC003 | Register 1 user with only BTC address | 201 Created, user registered with BTC address |
| TC004 | Register 1 user with only SVM address | 201 Created, user registered with SVM address |
| TC005 | Register 1 user with only TVM address | 201 Created, user registered with TVM address |
| TC006 | Register maximum allowed users (20) | 201 Created, all 20 users registered |
| TC007 | Register users with referral code | 201 Created, referral relationship established |
| TC008 | Register users with country information | 201 Created, country assigned to user wallets |
| TC009 | Register users with social login | 201 Created, social login linked to users |
| TC010 | Update existing users instead of creating duplicates | 201 Created, existing users updated |

#### 1.2 Edge Cases
| Test Case | Description | Expected Result |
|-----------|-------------|-----------------|
| TC011 | Register users with mixed wallet types | 201 Created, all wallet types processed |
| TC012 | Register users with legacy master public keys | 201 Created, legacy keys handled properly |
| TC013 | Register users with different device types (iOS/Android) | 201 Created, device type specific logic applied |
| TC014 | Register users with different user apps (SAHAL/SOUQ) | 201 Created, app-specific configuration applied |

### 2. Negative Test Cases

#### 2.1 Validation Errors
| Test Case | Description | Expected Result |
|-----------|-------------|-----------------|
| TC015 | Empty usersWalletsInfo array | 400 Bad Request, validation error |
| TC016 | Exceed maximum limit (21 users) | 400 Bad Request, array size validation error |
| TC017 | No wallet addresses provided | 400 Bad Request, "At least one wallet address required" |
| TC018 | Missing deviceId | 400 Bad Request, required field validation |
| TC019 | Missing deviceType | 400 Bad Request, required field validation |
| TC020 | Missing fcmToken | 400 Bad Request, required field validation |
| TC021 | Missing masterPubKey | 400 Bad Request, required field validation |
| TC022 | Invalid deviceType | 400 Bad Request, enum validation error |
| TC023 | Invalid userApp | 400 Bad Request, enum validation error |
| TC024 | Invalid socialLoginId (negative) | 400 Bad Request, positive number validation |
| TC025 | Invalid countryId (negative) | 400 Bad Request, positive number validation |

#### 2.2 Duplicate Validation
| Test Case | Description | Expected Result |
|-----------|-------------|-----------------|
| TC026 | Duplicate master public keys | 400 Bad Request, "Duplicate master public key found" |
| TC027 | Duplicate EVM wallet addresses | 400 Bad Request, "Duplicate evm wallet address found" |
| TC028 | Duplicate BTC wallet addresses | 400 Bad Request, "Duplicate btc wallet address found" |
| TC029 | Duplicate SVM wallet addresses | 400 Bad Request, "Duplicate svm wallet address found" |
| TC030 | Duplicate TVM wallet addresses | 400 Bad Request, "Duplicate tvm wallet address found" |
| TC031 | Duplicate legacy master public keys | 400 Bad Request, "Duplicate legacy master public key found" |

#### 2.3 Address Validation
| Test Case | Description | Expected Result |
|-----------|-------------|-----------------|
| TC032 | Invalid EVM address format | 400 Bad Request, address validation error |
| TC033 | Invalid BTC address format | 400 Bad Request, address validation error |
| TC034 | Invalid SVM address format | 400 Bad Request, address validation error |
| TC035 | Invalid TVM address format | 400 Bad Request, address validation error |
| TC036 | EVM address with special characters | 400 Bad Request, address validation error |
| TC037 | BTC address with invalid checksum | 400 Bad Request, address validation error |
| TC038 | SVM address with wrong length | 400 Bad Request, address validation error |
| TC039 | TVM address with invalid format | 400 Bad Request, address validation error |


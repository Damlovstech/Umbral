# Umbral - Shadow Treasury Monitoring System

**Umbral** is an advanced shadow monitoring smart contract designed as a sophisticated subsidiary to treasury monitoring systems. The name "Umbral" refers to the complete shadow where direct light is cut off, perfectly representing its purpose of detecting hidden or obscured activities in DAO treasury operations.

## Overview

Umbral specializes in detecting anomalies, patterns, and hidden activities that traditional monitoring might miss. It employs advanced analytics, machine learning-like pattern recognition, and multi-layered confidence scoring to identify suspicious treasury behaviors and provide comprehensive shadow analysis.

## Core Features

### Shadow Activity Detection
- **Real-time Monitoring**: Continuous detection of hidden or suspicious treasury activities
- **Confidence Scoring**: Multi-factor analysis providing reliability metrics for each detection
- **Severity Classification**: 10-level severity system for prioritizing detected activities
- **Resolution Tracking**: Complete lifecycle management from detection to resolution

### Pattern Recognition System
- **Signature-based Detection**: Identifies recurring suspicious patterns in treasury operations
- **Adaptive Learning**: Pattern confidence adjusts based on validation outcomes
- **False Positive Reduction**: Built-in mechanisms to minimize incorrect detections
- **Custom Pattern Creation**: Allows creation of organization-specific detection patterns

### Advanced Analytics
- **Discrepancy Analysis**: Compares reported versus calculated treasury balances
- **Anomaly Scoring**: Sophisticated algorithms for quantifying suspicious activities
- **Confidence Intervals**: Statistical confidence measurements for all calculations
- **Trend Analysis**: Historical pattern analysis for predictive insights

### Shadow Snapshots
- **Comparative Analysis**: Side-by-side comparison of reported and calculated treasury states
- **Verification System**: Multi-step verification process for snapshot accuracy
- **Historical Tracking**: Maintains detailed history of treasury state changes
- **Real-time Updates**: Continuous snapshot creation for ongoing monitoring

## Smart Contract Architecture

### Data Structures

#### Shadow Activities
Tracks detected hidden activities with comprehensive metadata including confidence scores, severity levels, and resolution status.

#### Detection Patterns
Stores signature-based patterns for recurring anomaly detection with adaptive confidence scoring.

#### Shadow Snapshots
Maintains comparative treasury state data for discrepancy analysis and verification.

#### Anomaly Rules
Configurable detection rules with customizable thresholds, time windows, and sensitivity settings.

### Permission System

Umbral implements a sophisticated 5-tier access control system:

- **Level 1**: Basic monitoring access
- **Level 2**: Activity confirmation capabilities  
- **Level 3**: Pattern creation permissions
- **Level 4**: Rule modification authority
- **Level 5**: System administration rights

### Security Model

- **Granular Permissions**: Separate permissions for detection, confirmation, pattern creation, and rule modification
- **Multi-layer Validation**: Comprehensive input validation and authorization checks
- **Overflow Protection**: Safe arithmetic operations preventing calculation errors
- **Emergency Controls**: System-wide toggles for immediate response capabilities

## Key Functions

### Administrative Functions

#### `grant-shadow-permissions`
Assigns monitoring permissions to users with specified access levels and capabilities.

```clarity
(grant-shadow-permissions dao-id monitor can-detect can-confirm can-create can-modify access-level)
```

#### `update-system-sensitivity`
Adjusts global sensitivity settings for detection algorithms.

#### `toggle-system-status`
Enables or disables the entire monitoring system for maintenance or emergency situations.

### Core Monitoring Functions

#### `create-shadow-activity`
Records newly detected hidden or suspicious activities with confidence scoring.

```clarity
(create-shadow-activity dao-id activity-type detection-method hidden-amount apparent-amount severity-level)
```

#### `create-detection-pattern`
Establishes new signature patterns for automated detection of recurring anomalies.

#### `create-shadow-snapshot`
Captures current treasury state for comparative analysis and discrepancy detection.

#### `create-anomaly-rule`
Sets up automated detection rules with customizable parameters and thresholds.

### Validation Functions

#### `confirm-shadow-activity`
Validates detected activities and updates pattern confidence based on confirmation results.

#### `calculate-discrepancy-ratio`
Computes the ratio between reported and calculated amounts for anomaly scoring.

#### `calculate-confidence-score`
Generates confidence metrics based on sample size, consistency, and verification factors.

## Detection Types

Umbral supports five distinct detection methodologies:

- **Anomaly Detection**: Identifies statistical outliers in treasury operations
- **Pattern Recognition**: Detects recurring suspicious behavior signatures  
- **Velocity Analysis**: Monitors transaction speed and frequency anomalies
- **Hidden Activity**: Discovers concealed or obfuscated treasury operations
- **Correlation Analysis**: Identifies suspicious relationships between activities

## Configuration Options

### Sensitivity Settings
- **Global Sensitivity**: System-wide detection sensitivity (0-100%)
- **Individual Thresholds**: Per-rule sensitivity configurations
- **Time Windows**: Configurable analysis periods for different detection types

### Confidence Thresholds
- **Minimum Confidence**: Required confidence level for activity reporting (default: 75%)
- **Pattern Confidence**: Adaptive confidence scoring for pattern-based detection
- **Verification Requirements**: Multi-step validation for high-severity detections

### Analysis Parameters
- **Analysis Depth**: Configurable depth for historical pattern analysis
- **Sample Size Requirements**: Minimum data requirements for reliable scoring
- **Retention Periods**: Data retention settings for different activity types

## Integration Capabilities

Umbral is designed to integrate seamlessly with existing treasury monitoring systems:

- **TreasuryWatch Compatibility**: Native integration with TreasuryWatch contract systems
- **External API Support**: RESTful endpoints for third-party system integration
- **Event Broadcasting**: Real-time event emission for downstream processing
- **Data Export**: Comprehensive reporting and analytics export capabilities

## Deployment Considerations

### Network Requirements
- **Stacks Blockchain**: Designed for Stacks blockchain deployment
- **Clarity Language**: Written in Clarity smart contract language
- **Block Confirmation**: Utilizes block height for timestamp and ordering

### Performance Optimization
- **Efficient Storage**: Optimized map structures for gas efficiency
- **Calculation Caching**: Analytics caching system for improved performance
- **Batch Processing**: Support for bulk operations where applicable

### Maintenance Features
- **System Toggles**: Emergency shutdown capabilities
- **Upgradeable Parameters**: Adjustable thresholds and sensitivity settings
- **Historical Cleanup**: Automated cleanup of expired detection data

## Usage Examples

### Basic Shadow Detection
```clarity
;; Grant detection permissions
(grant-shadow-permissions u1 'SP123... true false false false u2)

;; Create detection rule
(create-anomaly-rule u1 "High-value anomaly" "anomaly" u1000000 u144 u7500)

;; Record detected activity
(create-shadow-activity u1 "hidden" "pattern-match" u500000 u100000 u8)
```

### Pattern Analysis
```clarity
;; Create detection pattern
(create-detection-pattern u1 "velocity" "rapid-sequential-withdrawals")

;; Create comparative snapshot
(create-shadow-snapshot u1 u1 u1000000 u950000 u50000 u3)

;; Confirm detected activity
(confirm-shadow-activity u1 true)
```

## Security Considerations

### Access Control
- All sensitive functions require appropriate permission levels
- Multi-signature capabilities for high-level administrative functions
- Comprehensive audit trails for all system interactions

### Data Integrity
- Immutable activity records once created
- Cryptographic verification of snapshot data
- Tamper-evident pattern signatures

### Privacy Protection
- Configurable data retention periods
- Optional anonymization of sensitive detection data
- Compliance with applicable privacy regulations


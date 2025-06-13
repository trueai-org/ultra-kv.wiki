# UltraKV C# Database Engine - Comprehensive API Documentation

## Table of Contents
1. [Project Overview](#project-overview)
2. [Quick Start](#quick-start)
3. [Core Components](#core-components)
4. [Configuration Details](#configuration-details)
5. [API Reference](#api-reference)
6. [Advanced Features](#advanced-features)
7. [Performance Optimization](#performance-optimization)
8. [Best Practices](#best-practices)
9. [Code Examples](#code-examples)

---

**Language:** [中文](wiki/Home-zh) | **English**

---

## Project Overview

UltraKV is a high-performance C# key-value database engine featuring an in-memory index with disk storage architecture. It supports generic key-value pair storage, data compression, encryption, batch operations, and more.

### Core Features
- **High Performance**: In-memory indexing + disk storage for fast read/write operations
- **Type Safety**: Generic design supporting any type of key-value pairs
- **Data Security**: AES256-GCM encryption and multiple compression algorithms
- **Batch Operations**: Efficient batch insert and delete operations
- **Auto Maintenance**: Automatic compaction and index rebuilding
- **Multi-Engine Management**: Support for managing multiple database instances

## Quick Start

### 1. Basic Usage

```csharp
// Create database engine
using var engine = new UltraKVEngine<string, string>("./test.ultrakv");

// Insert data
engine.Put("user:1001", "John Doe");
engine.Put("user:1002", "Jane Smith");

// Read data
var user = engine.Get("user:1001");
Console.WriteLine($"User: {user}"); // Output: User: John Doe

// Check if key exists
bool exists = engine.ContainsKey("user:1001");

// Delete data
engine.Delete("user:1002");

// Persist to disk
engine.Flush();
```

### 2. Multi-Engine Management

```csharp
// Create engine manager
using var manager = new UltraKVManager<string, object>("./databases");

// Get engines for different purposes
var userEngine = manager.GetEngine("users");
var sessionEngine = manager.GetEngine("sessions");
var cacheEngine = manager.GetEngine("cache");

// Use different engines
userEngine.Put("user:1001", new { Name = "John", Age = 30 });
sessionEngine.Put("session:abc123", new { UserId = 1001, LoginTime = DateTime.Now });
cacheEngine.Put("cache:data1", "cached_value");

// Batch flush all engines
manager.FlushAll();
```

## Core Components

### 1. UltraKVEngine<TKey, TValue>

The main database engine class responsible for key-value storage, retrieval, and management.

```csharp
public class UltraKVEngine<TKey, TValue> : IDisposable where TKey : notnull
```

### 2. UltraKVManager<TKey, TValue>

Multi-engine manager for managing multiple database instances.

```csharp
public class UltraKVManager<TKey, TValue> : IDisposable where TKey : notnull
```

### 3. UltraKVConfig

Database configuration class controlling various behaviors and performance parameters.

```csharp
public class UltraKVConfig
```

## Configuration Details

### UltraKVConfig Options

#### Basic Configuration

| Parameter | Type | Default | Description |
|-----------|------|---------|-------------|
| `MemoryModeEnabled` | bool | false | Enable memory mode |
| `ValueCacheEnabled` | bool | false | Enable value caching |
| `ValueCacheSeconds` | int | 3600 | Value cache duration (seconds) |
| `UpdateValidationEnabled` | bool | false | Enable update validation |
| `MaxKeyLength` | int | 4096 | Maximum key length (bytes) |

#### Storage Configuration

| Parameter | Type | Default | Description |
|-----------|------|---------|-------------|
| `CompressionType` | CompressionType | None | Compression algorithm type |
| `EncryptionType` | EncryptionType | None | Encryption algorithm type |
| `HashType` | HashType | XXH3 | Hash algorithm type |
| `EncryptionKey` | string? | null | Encryption key |

#### Performance Configuration

| Parameter | Type | Default | Description |
|-----------|------|---------|-------------|
| `FileStreamBufferSizeKB` | int | 64 | File stream buffer size (KB) |
| `WriteBufferEnabled` | bool | true | Enable write buffering |
| `WriteBufferSizeKB` | int | 1024 | Write buffer size (KB) |
| `WriteBufferTimeThresholdMs` | int | 5000 | Write buffer time threshold (ms) |

#### Maintenance Configuration

| Parameter | Type | Default | Description |
|-----------|------|---------|-------------|
| `AutoCompactEnabled` | bool | false | Enable auto compaction |
| `AutoCompactThreshold` | byte | 50 | Auto compaction threshold (%) |
| `FlushInterval` | ushort | 5 | Flush interval (seconds) |
| `IndexRebuildThreshold` | byte | 20 | Index rebuild threshold (%) |
| `FileUpdateMode` | FileUpdateMode | Append | File update mode |

### Predefined Configurations

```csharp
// Default configuration
var defaultConfig = UltraKVConfig.Default;

// Minimal configuration (for resource-constrained environments)
var minimalConfig = UltraKVConfig.Minimal;

// Secure configuration (with encryption and compression)
var secureConfig = UltraKVConfig.Secure("MySecureKey32BytesLong!@#$%^&*()");

// Debug configuration (enables all validations)
var debugConfig = UltraKVConfig.Debug;

// SSD optimized configuration
var ssdConfig = UltraKVConfig.SSD;

// HDD optimized configuration
var hddConfig = UltraKVConfig.HDD;

// Strict mode configuration
var strictConfig = UltraKVConfig.Strict;
```

### Advanced Configuration Example

```csharp
var config = new UltraKVConfig
{
    // Performance settings
    FileStreamBufferSizeKB = 1024,     // 1MB buffer
    WriteBufferSizeKB = 2048,          // 2MB write buffer
    FlushInterval = 10,                // Auto-flush every 10 seconds
    
    // Compression and encryption
    CompressionType = CompressionType.LZ4,
    EncryptionType = EncryptionType.AES256GCM,
    EncryptionKey = "MySecureKey32BytesLong!@#$%^&*()",
    
    // Maintenance settings
    AutoCompactEnabled = true,         // Enable auto compaction
    AutoCompactThreshold = 30,         // 30% fragmentation triggers compaction
    IndexRebuildThreshold = 25,        // 25% deletions trigger index rebuild
    
    // File update mode
    FileUpdateMode = FileUpdateMode.Append  // Append mode (high performance)
};

var engine = new UltraKVEngine<string, object>("./database.ultrakv", config);
```

## API Reference

### UltraKVEngine<TKey, TValue> Methods

#### Basic Operations

##### Put(TKey key, TValue value)
Insert or update a key-value pair.

```csharp
public void Put(TKey key, TValue value)
```

**Parameters:**
- `key`: Key, cannot be null
- `value`: Value

**Example:**
```csharp
engine.Put("user:1001", "John Doe");
engine.Put("config:timeout", 30);
```

##### Set(TKey key, TValue value)
Insert or update a key-value pair (alias for Put).

```csharp
public void Set(TKey key, TValue value)
```

##### Get(TKey key)
Retrieve value by key.

```csharp
public TValue? Get(TKey key)
```

**Parameters:**
- `key`: Key to search for

**Returns:**
- Returns the corresponding value if found, otherwise returns default(TValue)

**Example:**
```csharp
var user = engine.Get("user:1001");
if (user != null)
{
    Console.WriteLine($"Found user: {user}");
}
```

##### ContainsKey(TKey key)
Check if key exists.

```csharp
public bool ContainsKey(TKey key)
```

**Parameters:**
- `key`: Key to check

**Returns:**
- Returns true if exists, false otherwise

**Example:**
```csharp
if (engine.ContainsKey("user:1001"))
{
    Console.WriteLine("User exists");
}
```

##### Remove(TKey key)
Delete record with specified key.

```csharp
public bool Remove(TKey key)
```

**Parameters:**
- `key`: Key to delete

**Returns:**
- Returns true if successfully deleted, false if key doesn't exist

##### Delete(TKey key)
Delete record with specified key (alias for Remove).

```csharp
public bool Delete(TKey key)
```

#### Batch Operations

##### SetBatch(Dictionary<TKey, TValue> items, bool skipDuplicates = true)
Batch insert key-value pairs.

```csharp
public int SetBatch(Dictionary<TKey, TValue> items, bool skipDuplicates = true)
```

**Parameters:**
- `items`: Dictionary of key-value pairs to insert
- `skipDuplicates`: Whether to skip duplicate keys (default true)

**Returns:**
- Number of successfully inserted records

**Example:**
```csharp
var batch = new Dictionary<string, string>
{
    ["user:1001"] = "John Doe",
    ["user:1002"] = "Jane Smith",
    ["user:1003"] = "Bob Wilson"
};

int inserted = engine.SetBatch(batch);
Console.WriteLine($"Inserted {inserted} records");
```

##### SetBatch(KeyValuePair<TKey, TValue>[] items, bool skipDuplicates = true)
Batch insert key-value pair array.

```csharp
public int SetBatch(KeyValuePair<TKey, TValue>[] items, bool skipDuplicates = true)
```

##### SetBatch(IEnumerable<KeyValuePair<TKey, TValue>> items, bool skipDuplicates = true)
Batch insert key-value pair collection.

```csharp
public int SetBatch(IEnumerable<KeyValuePair<TKey, TValue>> items, bool skipDuplicates = true)
```

##### DeleteBatch(List<TKey> batchKeys)
Batch delete.

```csharp
public int DeleteBatch(List<TKey> batchKeys)
```

**Parameters:**
- `batchKeys`: List of keys to delete

**Returns:**
- Number of successfully deleted records

**Example:**
```csharp
var keysToDelete = new List<string> { "user:1001", "user:1002" };
int deleted = engine.DeleteBatch(keysToDelete);
Console.WriteLine($"Deleted {deleted} records");
```

#### Maintenance Operations

##### Flush()
Force flush data to disk.

```csharp
public void Flush()
```

**Example:**
```csharp
// Force flush after inserting data
engine.Put("important:data", "critical_value");
engine.Flush(); // Ensure data is immediately written to disk
```

##### Clear()
Clear all data.

```csharp
public void Clear()
```

**Example:**
```csharp
engine.Clear(); // Delete all data
```

##### Compact(bool allCompact = false)
Execute compaction operation to eliminate file fragmentation.

```csharp
public void Compact(bool allCompact = false)
```

**Parameters:**
- `allCompact`: Whether to perform full compaction (default false, preserves index expansion space)

**Example:**
```csharp
// Standard compaction (preserves index space)
engine.Compact();

// Full compaction (minimizes file size)
engine.Compact(true);
```

##### ShouldCompact()
Check if compaction operation is needed.

```csharp
public bool ShouldCompact()
```

**Returns:**
- Returns true if compaction is needed

#### Query Operations

##### Keys
Get collection of all keys.

```csharp
public IEnumerable<TKey> Keys { get; }
```

**Example:**
```csharp
foreach (var key in engine.Keys)
{
    Console.WriteLine($"Key: {key}");
}
```

##### Values
Get collection of all values.

```csharp
public IEnumerable<TValue> Values { get; }
```

##### GetAllKeys()
Get list of all keys.

```csharp
public List<TKey> GetAllKeys()
```

**Example:**
```csharp
var allKeys = engine.GetAllKeys();
Console.WriteLine($"Total keys: {allKeys.Count}");

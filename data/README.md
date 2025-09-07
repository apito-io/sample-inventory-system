# Inventory Management Sample Data

This folder contains realistic sample data for the Inventory Management System template:

## Multi-Warehouse Structure

```
data/
├── product/            # 40 products with specifications
│   ├── [uuid].json     # Individual product files
│   └── relation.json   # Product relationships
├── category/           # 10 categories
│   ├── [uuid].json     # Individual category files
│   └── relation.json   # Category relationships
├── supplier/           # 15 suppliers
│   ├── [uuid].json     # Individual supplier files
│   └── relation.json   # Supplier relationships
├── warehouse/          # 15 warehouses with geo-location
│   ├── [uuid].json     # Individual warehouse files
│   └── relation.json   # Warehouse relationships
├── stock_movement/     # 15 movement records
│   ├── [uuid].json     # Individual movement files
│   └── relation.json   # Movement relationships
└── purchase_order/     # 15 purchase orders
    ├── [uuid].json     # Individual order files
    └── relation.json   # Order relationships
```

## Sample Data Features

### Products (40 records)

- Complete inventory items with SKUs and barcodes
- Category classifications and specifications
- Unit prices and reorder levels
- Supplier relationships

### Categories (10 records)

- Product categorization system
- Hierarchical category structure
- Category-specific attributes

### Suppliers (15 records)

- Vendor and supplier information
- Contact details and payment terms
- Performance ratings and status tracking
- Address information with geo-coordinates

### Warehouses (15 records)

- Storage locations with geo-coordinates
- Capacity and management information
- Warehouse types (Distribution, Storage, etc.)
- Manager assignments and contact details

### Stock Movements (15 records)

- Inventory transaction tracking
- Movement types: IN, OUT, TRANSFER, ADJUSTMENT
- Quantity tracking and reference numbers
- Date tracking and audit trails

### Purchase Orders (15 records)

- Supplier order management
- Order status and tracking
- Line items with repeated field structure
- Delivery dates and amounts

## Relationship Format

### Product Relations

```json
{
  "product-uuid": {
    "category": {
      "relation_type": "has_one",
      "id": "category-uuid"
    },
    "supplier": {
      "relation_type": "has_one",
      "id": "supplier-uuid"
    }
  }
}
```

### Warehouse Relations

```json
{
  "warehouse-uuid": {
    "stock_movement": {
      "relation_type": "has_many",
      "ids": ["movement-uuid-1", "movement-uuid-2"]
    }
  }
}
```

## Geo-Location Features

- Supplier locations with coordinates
- Warehouse locations for logistics
- Distribution center mapping
- Location-based inventory management

## Complex Field Types

### Repeated Fields (Purchase Order Items)

- Line item structure with product references
- Quantity and pricing per item
- Dynamic order composition

### Object Fields (Product Specifications)

- Structured product attributes
- Technical specifications
- Custom properties per product category

## Data Generation

This data was generated using the Apito Data Generator:

```bash
# Regenerate data
./apito-gen
```

## Statistics

- **Total Files**: 116
- **Products**: 40 with complete inventory details
- **Categories**: 10 with product classifications
- **Suppliers**: 15 vendor profiles with geo-data
- **Warehouses**: 15 storage locations with coordinates
- **Stock Movements**: 15 transaction records
- **Purchase Orders**: 15 supplier orders with line items
- **Relationships**: 100% coverage with proper foreign keys
- **UUID Format**: All files use UUID v4 naming
- **Geo Features**: Location data for suppliers and warehouses
- **Complex Types**: Repeated fields and object structures

---

**Note**: This demonstrates comprehensive inventory management patterns with multi-warehouse support, supplier management, and complex data relationships suitable for manufacturing, distribution, and retail operations.

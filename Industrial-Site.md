# 🏭 Industrial Sites Mod - Overview
**Mod Objective:** Introduce production modules (inspired by *Anno 2205*) to create optimized, aesthetic, and large-scale industries in *Anno 1800*. Also feature an end game Company system (still wip).

## **Key Features:**
 | Feature | Description |
 |---|---|
 | **Production Modules** | Boost production (based on the farms mechanic design) |
 | **Logistics Depots**  | Required for some factories to operate. Load/unload goods. (based on the fertilizer mechanic) |
 | **Energy module** | Built in in the game, with the “Requires Electricity” or “Boosted by Electricity”. No need to change this.
 | **Workforce Flexibility** | Mix workforce tiers (e.g., main building uses engineers, modules use workers). |
 | **Company and Policies**  | A WIP end-game mechanic designed to consolidate a range of industries into a single one, enabling a layout that is modular, efficient and aesthetically pleasing. This mechanic will place greater demands on the end-game economy. |

# 📦 How to Use Companies & Items

> ℹ️ This feature has been partially implemented and will undergo numerous improvements in future updates.

- **Companies** act as the core of your industry.
- **Items** (e.g., "Industry Expansion: Fabric") can be activated in the company interface:
  - **Left-click** to activate (you’ll hear a sound).
  - **Right-click** to deactivate.

# 🏗️ Industries

## 🧵 Textile Industry
### **1. Textile Company**
 | Icon | Item/Policy | Effect |
 |---|---|---|
 | <img src="./icons/industrial-site/textile/icon_product.png" width="32" /> | Industry Expansion: Fabric | Weavers use **Fabric** instead of specific textiles (wool, cotton, etc.). |
 | <img src="./icons/industrial-site/textile/icon_worker.png" width="32" />  | Team Change | Replaces **artisans** with **workers** in all textile buildings (+100% maintenance cost). |

### **2. Spinning Mills**
**Requires:** Road connection + **Spinning Mill Depot** (see below).
 | Icon | Type | Input | Output |
 |---|---|---|---|
 | <img src="./icons/industrial-site/textile/icon_textile_wool.png" width="32" /> | Wool Fabric | Wool | 1t Fabric |
 | <img src="./icons/industrial-site/textile/icon_textile_wool_2.png" width="32" /> | Exotic Wool Fabric | Alpaca Wool | 2t Fabric |
 | <img src="./icons/industrial-site/textile/icon_textile_felt.png" width="32" /> | Felt Fabric | Felt | 3t Fabric |
 | <img src="./icons/industrial-site/textile/icon_textile_cotton.png" width="32" /> | Cotton Fabric | Cotton | 4t Fabric |
 | <img src="./icons/industrial-site/textile/icon_textile_linen.png" width="32" /> | Linen Fabric | Linen | 6t Fabric |

#### **Modules:**
 | Icon | Type | Module |
 |---|---|---|
 | <img src="./icons/industrial-site/textile/icon_textile_logistic_depot.png" width="32" /> | **Spinning Mill Depot** | **Required** for production. One depot per mill |
 | <img src="./icons/industrial-site/icon_module.png" width="32" /> | **Spinning Mill Module** | Boosts production. 4 modules per mill. **No road needed**. |

### **3. Weavers**
**Requires:** Road connection + **Weaver Depot** (see below).
 | Icon | Type | Output | Notes |
 |---|---|---|---|
 | <img src="./icons/industrial-site/textile/icon_working_cloth_0.png" width="32" /> | Work Clothes | Work clothes | |
 | <img src="./icons/industrial-site/textile/icon_bowler_hat_0.png" width="32" /> | Bowler Hats | Bowler Hats | |
 | <img src="./icons/industrial-site/textile/icon_suits_0.png" width="32" /> | Suits | Suits | *Compatibility:* Produces <img src="./icons/industrial-site/textile/icon_suits_combined.png" width="32" /> **combined suits** with Jakob’s mods. |
 | <img src="./icons/industrial-site/textile/icon_tapestries_0.png" width="32" /> | Tapestries | Tapestries | |

#### **Modules:**
 | Icon | Type | Module |
 |---|---|---|
 | <img src="./icons/industrial-site/textile/icon_textile_logistic_depot.png" width="32" /> | **Weaver Depot** | **Required** for production. One depot per weaver | icon_textile_linen type. | 
 | <img src="./icons/industrial-site/icon_module.png" width="32" /> | **Weaver Module** | Boosts production. 4 modules per weaver. **No road needed**. |

---

## 🧱 Brick Industry
### **1. Brick Company**
 | Icon | Item/Policy | Effect |
 |---|---|---|
 | <img src="./icons/industrial-site/brick/icon_product.png" width="32" /> | Industry Expansion: Adobe Bricks | Produces **Mud Bricks** (lower productivity). |
 | <img src="./icons/industrial-site/brick/icon_product.png" width="32" /> | Excavation: Quartz Sand  | **Large Clay Pit** produces **Quartz Sand**. |

### **2. Productions Buildings**

 | Icon | Type | Effect |
 |---|---|---|
 | <img src="./icons/industrial-site/brick/icon_brick.png" width="32" /> | **Brickworks** | **Requires:** Road connection + **Brick Depot**. |
 | <img src="./icons/industrial-site/brick/icon_clay.png" width="32" /> | **Large Clay Pit** | **No clay deposit required**. Extracts clay for brick production. |

#### **Modules:**
 | Icon | Module | Effect |
 |---|---|---|
 | <img src="./icons/industrial-site/icon_logistic_depot.png" width="32" /> | **Brick Depot** | **Required** for **Brickworks** production. |
 | <img src="./icons/industrial-site/icon_module.png" width="32" /> | **Brick Kilns Module** | Boosts production. **No road needed**. |

---

## ⚙️ Steel Industry
### **1. Steel Company**
 | Icon | Item/Policy | Effect |
 |---|---|---|
 | <img src="./icons/industrial-site/steel/icon_research_beam.png" width="32" /> | Industry Expansion: Beams | Produces **Steel Beams** (lower productivity). |

### **2. Blast Furnace**

 | Icon | Type | Effect |
 |---|---|---|
 | <img src="./icons/industrial-site/icon_logistic_depot.png" width="32" /> | **Blast Furnace** | **Requires** road + railway connection + **Ore Depot**. |

#### **Modules:**
 | Icon | Module | Effect |
 |---|---|---|
 | <img src="./icons/industrial-site/steel/icon_coal_storage_01.png" width="32" /> | **Ore Depot** | **Required** for the **Blast Furnace** to operate. Centralizes ore storage. |
 | <img src="./icons/industrial-site/icon_module.png" width="32" /> |  **Blast Furnace Module** | Boosts production. **No road needed**. |
 | <img src="./icons/industrial-site/steel/icon_warehouse_steel.png" width="32" /> |  **Warehouse: Steel Sheets** | **Unloads steel sheets** from the Blast Furnace. **Requires** road + railway connection |

---

## 🧪 Chemical Industry
### **1. Chemical Society**
 | Icon | Item/Policy | Effect |
 |---|---|---|
 | <img src="./icons/industrial-site/chemical/icon_product.png" width="32" /> | Chemical Innovation: Synthesis | Replaces inputs in **all chemical productions** (including vanilla) with **Chemical Compound**. |
 | <img src="./icons/industrial-site/chemical/icon_product.png" width="32" /> | Industry Expansion | Increases module limit, maintenance costs, and reduces attractiveness. |

### **2. Chemical Plant Site**
**Requires:** Road connection.
 | Icon | Type | Output | Notes |
 |---|---|---|---|
 | <img src="./icons/industrial-site/chemical/icon_bulk_lacquer_01.png" width="32" />| Lacquer | Lacquer | |
 | <img src="./icons/industrial-site/chemical/icon_bulk_celluloid_01.png" width="32" />| Celluloid | Celluloid | |
 | <img src="./icons/industrial-site/chemical/icon_bulk_ethanol_01.png" width="32" />| Ethanol | Ethanol | *New in Old World* (added by mod). |
 | <img src="./icons/industrial-site/chemical/icon_bulk_chemicals_01.png" width="32" />| Chemical Compound | Chemical Compound | *New* (added by mod). |

#### **Modules:**
 | Icon | Module | Effect |
 |---|---|---|
 | <img src="./icons/industrial-site/chemical/icon_chemical_logistic_depot.png" width="32" /> | **Chemical Depot** | **Required** for production. One depot per plant | <img src="./icons/industrial-site/icon_module.png" width="32" /> type.
 | <img src="./icons/industrial-site/icon_module.png" width="32" /> | **Chemical Module** | Boosts production. **No road needed**. 6 modules per plant |

### **3. Chemical Complex Site**
**Requires:** Road + railway connection.
 | Icon | Type | Output |
 |---|---|---|
 | <img src="./icons/industrial-site/chemical/icon_bulk_lacquer_01.png" width="32" />| Lacquer | Lacquer Cans |
 | <img src="./icons/industrial-site/chemical/icon_bulk_celluloid_01.png" width="32" />| Celluloid | Celluloid Crates |
 | <img src="./icons/industrial-site/chemical/icon_bulk_ethanol_01.png" width="32" />| Ethanol | Ethanol Cans |
 | <img src="./icons/industrial-site/chemical/icon_bulk_chemicals_01.png" width="32" />| Chemicals | Chemical Containers |

#### **Modules:**
 | Icon | Module | Effect |
 |---|---|---|
 | <img src="./icons/industrial-site/chemical/icon_chemical_logistic_depot.png" width="32" /> | **Chemical Depot** | **Required** for production. **Railway connection needed** for Chemical Compound plants. | <img src="./icons/industrial-site/icon_module.png" width="32" /> type.
 | <img src="./icons/industrial-site/icon_module.png" width="32" /> | **Chemical Module** | Boosts production. Larger than standard modules. **No road needed**. 6 modules per plant |

### **4. Small Modular Factories**
 | Icon | Type | Output | Notes |
 |---|---|---|---|
 | <img src="./icons/industrial-site/chemical/icon_shampoo_half.png" width="32" /> | Shampoo | Shampoo | *Requires* **Tourist** DLC. Available in the shampoo chain |
 | <img src="./icons/industrial-site/chemical/icon_lemonade_half.png" width="32" /> | Lemonade | Lemonade | *Requires* **Tourist** DLC. Available in the lemonade chain | 
 | <img src="./icons/industrial-site/chemical/icon_souvenir_half.png" width="32" /> | Souvenir | Souvenir | *Requires* **Tourist** DLC. Available in the souvenir chain |
 | <img src="./icons/industrial-site/chemical/icon_soda_half.png" width="32" /> | Soda | Soda | *Requires* **Production Works** mod (Kurila). |

---

## ⛏️ Other Industries

### **1. Sifter**
- **Input:** Quartz Sand.
- **Output (every 1m30s):** Iron, Limestone, Gold, Copper, Zinc.

### **2. Crusher**
- **Input:** Minerals.
- **Output (every 2min):** Iron, Copper, Zinc, Coal, Gold.

### **3. Workshop**
 | Icon | Tool | Effect |
 |---|---|---|
 | <img src="./icons/industrial-site/workshop/icon_slicer.png" width="32" /> | **Slicer** | +Yield for food buildings. |
 | <img src="./icons/industrial-site/workshop/icon_hoist.png" width="32" /> | **Hoist** | +Production & workforce for heavy industries. |
 | <img src="./icons/industrial-site/workshop/icon_harvester.png" width="32" /> | **Harvester** | +Yield, maintenance, workforce, fire risk, and modules. |
 | <img src="./icons/industrial-site/workshop/icon_circular_saw.png" width="32" /> | **Circular Saw** | +Productivity & "forest density". |
 | <img src="./icons/industrial-site/workshop/icon_generator.png" width="32" /> | **Generator** | +Productivity & electricity for river buildings. *Requires* **River Building** mod (Taludas). |

---

# 🚂 Logistics

### **1. Freight Station**
- **Purpose:** Export/import goods via **train logistics** (similar to Taludas’ *Foreign Trading Company*).
- **Compatibility:**
  - Replaces *Land Oil Depot* mod.
  - Linked to Chemical Industry buildings.
- **⚠️ Warnings:**
  - May disrupt oil logistics if connected to the oil harbor.
  - Build on **small, independent railway segments**.

### **2. Freight Station Administration**
- **Input:** Trade Licence (from Taludas’ mod).
- **Effect:** Increases capacity for trade agreements.

### **3. Export/Import Freight Docks**
 | Icon | Type | Input/Output | Trade Licence (Output) | Notes |
 |---|---|----|---|---|
 | <img src="./icons/industrial-site/freight_station/icon_export_freight_beer.png" width="32" /> | **Export: Beer** | Beer | 1 every 2min | |
 | <img src="./icons/industrial-site/freight_station/icon_export_freight_oil.png" width="32" /> | **Export: Oil** | Oil | 1 every 2min | *Requires railway*. |
 | <img src="./icons/industrial-site/freight_station/icon_export_freight_coal.png" width="32" /> | **Export: Coal** | Coal | 1 every 5min | |
 | <img src="./icons/industrial-site/freight_station/icon_export_freight_canned_food.png" width="32" /> | **Export: Canned Food** | Canned Food | 1 every 5min           | |
 | <img src="./icons/industrial-site/freight_station/icon_export_freight_spectacles.png" width="32" /> | **Export: Spectacles** | Spectacles | 1 every 2min           | |
 | <img src="./icons/industrial-site/freight_station/icon_import_freight_caoutchouc.png" width="32" /> | **Import: Caoutchouc** | 1 Trade Licence | 1 Caoutchouc every 2min | |

### **4. ⚠️ Known Issues**
1. **Railway Connections:**
   - Trains may disappear if the Freight Station is connected to the oil harbor. **Fix:** Disconnect the buildings.
2. **Port Proximity:**
   - Building near the port may cause logistics problems.

---

# 🔗 Compatibility Notes
 | Mods | Notes |
 |---|---|
 | **Jakob’s Industrial Cities** | Chemical Complexes use similar mechanics. |
 | **Production Works (Kurila)** | Required for **Soda** production. |
 | **River Building (Taludas)** | Required for **Generator** tool. |
 | **Land Oil Depot** | Freight Station acts as a replacement. |
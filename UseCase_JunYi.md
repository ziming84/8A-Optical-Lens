# Use Case: Inventory Management

**Student:** LEE JUN YI  
**Business Need:** Inventory Management  
**UC:** Monitoring quantity of stocks and generate purchase order drafts for low-stock items  

**Actor:** Staff member  

**Goal:** Inspect real-time stock availability across optical product categories, highlighting items below minimum stock thresholds, and generate purchase order drafts for restocking  

**Preconditions:** Staff member is logged in with access to the centralised inventory management system  

### Main flow:
1. Staff member opens the view panel to monitor stock across product categories (frames, prescription lens blanks, contact lenses, and optical accessories)
2. System displays current in-stock items and compares each of their levels against its predefined minimum threshold
3. Staff member creates, updates, or edits an inventory record, or selects low-stock items that necessitate replenishment of stocks.
4. System updates stock availability, flags any items below minimum stock thresholds with a low-stock alert, and generates a purchase order draft for items needing restocking

### Alternative flow:
* **3a.** Invalid or incomplete inventory update data → system prompts staff member to correct the entry before saving
* **4a.** No items fall below the predefined minimum stock threshold → system indicates no low-stock alerts or restock drafts needed

**Postcondition:** Inventory records and stock availability are updated centrally, low-stock alerts are shown for below-threshold items, and purchase order drafts are generated for items needing restocking

***Expected Benefits:**
• Replaces the need for manual intervention.
• Orders are being made quicker and can be collected immediately.
• Proactive replenishment whenever products run low
• Systematic purchasing decision to streamline order draft creation.

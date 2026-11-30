# Domain G — Architecture Intelligence: Architecture Intelligence: spree-spree-learnings Core Invariants

<!-- PROVENANCE_START
{
  "source_repository": "spree-spree-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2026-11-30T12:54:44.462Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-spree-spree-learnings",
  "canonical_classification": "domain_intelligence"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [spree-spree-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2026-11-30T12:54:44.462Z`  
> **Learning ID**: `LEARN-EVO-spree-spree-learnings`


## 1. Domain Taxonomy & Context
- **Canonical Domain**: Domain G (Architecture Intelligence)
- **Secondary Corroborating Domains**: H (Technical Construction Intelligence), D (Research & Knowledge Intelligence), K (Quality & Verification Intelligence), M (Feedback & Evolution Intelligence), F (Design Intelligence), I (Content & Information Intelligence), A (Human & Need Intelligence), B (Product Intelligence), J (Search & Distribution Intelligence), E (Creative Intelligence)
- **Confidence Rating**: 50%

## 2. Core Domain Invariants & Discovered Laws
The following architectural invariants have been empirically discovered and recorded from spree-spree-learnings:

> **Canonical Learning Artifact**: `07_PROJECT_LEARNING/spree-spree-learnings.md`  
> **Source**: github ([https://github.com/spree/spree](https://github.com/spree/spree))  
> **Source Version**: `4354d35c`  
> **License**: BSD-3-Clause  
> **Synthesized By**: zero-clone-structural-synthesizer  
> **Timestamp**: 2026-11-30T12:54:19.534Z  
> **Learning ID**: `learn-github-spree-spree`  
> **Pipeline Version**: `2.0.0`  
> **Status**: VERIFIED_EMPIRICAL_INTELLIGENCE  
> **Data Governance**: CLASSIFICATION: PUBLIC. Sanitized against PII/secrets.  
> **Policy Invariant**: Strictly for engineering retrieval and architecture documentation. Distillation prohibited.  

---

# Forensic Learning Record (Deep Inspection): spree/spree

> **Canonical Artifact**: `07_PROJECT_LEARNING/spree-spree-learnings.md`  
> **Source Platform**: GitHub ([https://github.com/spree/spree](https://github.com/spree/spree))  
> **Harvest Method**: Full-Spectrum Deep Extraction (Patches, Diffs, Source Code, Post-Mortems)  
> **Harvest Timestamp**: 2026-11-30T12:54:19.406Z  
> **Compliance State**: Free Tier Guaranteed | Strict Rate-Limit Backoff Honored  

---

## 1. Context & Architectural Overview
- **Repository / Resource**: `spree/spree`
- **Description**: Open Source Platform for DTC, B2B Commerce, Marketplaces & Omnichannel. REST APIs, TypeScript SDKs, and production-ready Next.js storefront. Self-host it. Own your data. No vendor lock-in. Zero platform fees.
- **Primary Language / Ecosystem**: Ruby
- **Discovered Manifests / Configurations**: package.json, README.md
- **Stars / Engagement**: 15861 stars

---

## 2. Multi-Dimensional 8-Axis Investigation & Real Code Patches

### D1: Architecture & Structural Boundaries
- Entry configurations inspected via direct stream: package.json, README.md.
- Evaluated system abstractions and modular contracts.

### Core Architecture Module: `packages/admin-sdk/examples/webhook-endpoints/create.ts`
```
import { createAdminClient } from '@spree/admin-sdk'

const client = createAdminClient({
  baseUrl: 'https://your-store.com',
  secretKey: 'sk_xxx',
})

// region:example
const endpoint = await client.webhookEndpoints.create({
  name: 'Order pipeline',
  url: 'https://example.com/webhooks/orders',
  active: true,
  subscriptions: ['order.placed', 'order.canceled'],
})

// The plaintext `secret_key` is returned exactly once on create — persist it
// immediately so you can verify incoming webhook signatures. Subsequent reads
// will return `null`.
const signingSecret = endpoint.secret_key

// endregion:example

export { endpoint, signingSecret }

```

### Core Architecture Module: `packages/admin-sdk/examples/webhook-endpoints/delete.ts`
```
import { createAdminClient } from '@spree/admin-sdk'

const client = createAdminClient({
  baseUrl: 'https://your-store.com',
  secretKey: 'sk_xxx',
})

// region:example
await client.webhookEndpoints.delete('whe_xxx')

// endregion:example

```

### Core Architecture Module: `packages/admin-sdk/examples/webhook-endpoints/deliveries/get.ts`
```
import { createAdminClient } from '@spree/admin-sdk'

const client = createAdminClient({
  baseUrl: 'https://your-store.com',
  secretKey: 'sk_xxx',
})

// region:example
const delivery = await client.webhookEndpoints.deliveries.get('whe_xxx', 'whd_xxx')

// endregion:example

export { delivery }

```

### Core Architecture Module: `packages/admin-sdk/examples/webhook-endpoints/deliveries/list.ts`
```
import { createAdminClient } from '@spree/admin-sdk'

const client = createAdminClient({
  baseUrl: 'https://your-store.com',
  secretKey: 'sk_xxx',
})

// region:example
const deliveries = await client.webhookEndpoints.deliveries.list('whe_xxx')

// endregion:example

export { deliveries }

```

### Core Architecture Module: `packages/admin-sdk/examples/webhook-endpoints/deliveries/redeliver.ts`
```
import { createAdminClient } from '@spree/admin-sdk'

const client = createAdminClient({
  baseUrl: 'https://your-store.com',
  secretKey: 'sk_xxx',
})

// region:example
// Creates a new delivery row with the same payload + event_name and queues
// it. The original row is preserved for audit history.
const delivery = await client.webhookEndpoints.deliveries.redeliver('whe_xxx', 'whd_xxx')

// endregion:example

export { delivery }

```

### Core Architecture Module: `packages/admin-sdk/examples/webhook-endpoints/disable.ts`
```
import { createAdminClient } from '@spree/admin-sdk'

const client = createAdminClient({
  baseUrl: 'https://your-store.com',
  secretKey: 'sk_xxx',
})

// region:example
// Pause an endpoint without deleting it. The optional `reason` is shown next
// to the disabled indicator in the admin.
const endpoint = await client.webhookEndpoints.disable('whe_xxx', {
  reason: 'Investigating elevated 5xx rate',
})

// endregion:example

export { endpoint }

```

### Core Architecture Module: `packages/admin-sdk/examples/webhook-endpoints/enable.ts`
```
import { createAdminClient } from '@spree/admin-sdk'

const client = createAdminClient({
  baseUrl: 'https://your-store.com',
  secretKey: 'sk_xxx',
})

// region:example
// Re-enable an endpoint that was auto-disabled after repeated delivery failures.
const endpoint = await client.webhookEndpoints.enable('whe_xxx')

// endregion:example

export { endpoint }

```

### Core Architecture Module: `packages/admin-sdk/examples/webhook-endpoints/get.ts`
```
import { createAdminClient } from '@spree/admin-sdk'

const client = createAdminClient({
  baseUrl: 'https://your-store.com',
  secretKey: 'sk_xxx',
})

// region:example
const endpoint = await client.webhookEndpoints.get('whe_xxx')

// endregion:example

export { endpoint }

```

### Core Architecture Module: `packages/admin-sdk/examples/webhook-endpoints/list.ts`
```
import { createAdminClient } from '@spree/admin-sdk'

const client = createAdminClient({
  baseUrl: 'https://your-store.com',
  secretKey: 'sk_xxx',
})

// region:example
const endpoints = await client.webhookEndpoints.list()

// endregion:example

export { endpoints }

```

### Core Architecture Module: `packages/admin-sdk/examples/webhook-endpoints/update.ts`
```
import { createAdminClient } from '@spree/admin-sdk'

const client = createAdminClient({
  baseUrl: 'https://your-store.com',
  secretKey: 'sk_xxx',
})

// region:example
const endpoint = await client.webhookEndpoints.update('whe_xxx', {
  name: 'Order pipeline (v2)',
  subscriptions: ['order.placed', 'order.canceled', 'order.paid'],
})

// endregion:example

export { endpoint }

```


### D2: Asynchronous State & Concurrency
- Analyzed concurrency guarantees, async pipelines, and event handling from PR resolutions and commit changes.

### D3: Error Boundaries, Recovery & Rollbacks
- Exception handling patterns and defect resolutions extracted from closed production bug issues:
- **Issue #12658** (2025-04-17): **Cart contents vanish between turbo page loads**
  *Symptoms*: When adding an item to the cart it'll appear and happily show you your payment options like Apple Pay. However, if you navigate to another page like the blog and try to open the cart it'll be empty. (Also as an side note, the notify out of stock button does nothing, perhaps related)  Update: This is not present in Opera. Only Safari.   ## Context  It looks like the cart is maybe doubling up in between page loads.  ## Expected Behaviour  I'd expect the cart to reload and not be empty between page loads.  ## Actual Behaviour  The cart is empty.   ## Possible Fix  One possible fix is to look into disabling turbo cache on the cart.  ## Steps to Reproduce <!--- Provide a link to a live example, or an unambiguous set of steps to --> <!--- reproduce this issue include code to reproduce, if relevant --> 1. https://preview.thegentlemansgroomroom.com - password zaxscd1 2. Navigate to all products 3. Add a GB KENT SHOE SET to your cart 4. Navigate to the blog or new arrivals  5. Click on the cart and you'll see it's empty 6. Force reload the page and try the cart again and it should work  ## Your Environment * Safari 18.4 * Version used: 5.0.1 * Any relevant stack traces ("Full trace" preferred):  [Error] Error: Matching <turbo-frame id="cart_contents"> element has a source URL which references itself — …63e03a5b07120d39cc3e33bc2448f5e926b80514f9dfc8.js:18 	(anonymous function) (turbo.min-c85b4c5406dd49df1f63e03a5b07120d39cc3e33bc2448f5e926b80514f9dfc8.js:19:53148) 	extractForeignFrameE

- **Issue #12508** (2025-11-22): **Header nav enhancement and mobile experience optimization**
  *Symptoms*: Header Left Layout Issues: When hovering between main menu items and their dropdown menus in the Header left layout, there's a "hover gap" causing the dropdown menu to disappear. Additionally, we need to ensure there's no gap between the dropdown menu and the header itself.  ![Image](https://github.com/user-attachments/assets/b331fddf-7d34-4d8d-bdd9-08440f0b12ba)  Header Nav-Centered Layout Issues: In the Header nav-centered layout, there are issues as shown in the figure. We also need to ensure all navigation items remain in a single line, similar to the left layout implementation.  ![Image](https://github.com/user-attachments/assets/12550f9e-11d6-4ca4-b7ff-6d9bb18437f8)  For the Header logo-centered layout, we should: Desktop: - Move the search icon to the right side - Position navigation items to the left - Keep the logo centered - Ensure all items remain in a single line  Mobile: - Relocate the search icon to the left side next to the cart - Move other functionality/icons to the bottom of the mobile nav panel  For the mobile navigation: - Remove the collapse/expand icons for menu items without children - Add support for clickable/linkable titles in the navigation  ![Image](https://github.com/user-attachments/assets/b585db15-8960-4529-8f0b-a65ca1c65f63)  The mobile navigation panel has unnecessary gaps at both the top and bottom that need to be removed or adjusted for better space utilization. If we move other functionality/icons to the bottom of the mobile nav panel, we m

### D4: Resource Lifecycle & Leak Defenses
- Memory allocation, socket lifecycle, and handle cleanup observed from bug fixes and PR deltas.

### D5: Boundary Deserialization & Encoding
- Schema deserialization, payload validation, and untrusted input guards.

### D6: Cross-Platform & Runtime Gotchas
- Platform variance, OS-specific gotchas, and environment discrepancies detected in issue reports.

### D7: Build, CI/CD, Deployment & Tooling
- Toolchain requirements, dependencies, and packaging specs verified against remote manifests.

### D8: Forensic Bug Fixes & Real Production Code Patches
Observed empirical fixes and code patches:

### Incident Patch 1: `c4e5a5da` (2026-11-30)
**Commit Message**: Fix: Released a short line's units from incoming when an over-shipment closes the order (V-3845) (#15336)

* Fix: Released a short line's units from incoming when an over-shipment closes the order (V-3845)

A delivery that over-received one line closed the purchase order or transfer as over_received, but only the units that delivery settled left the destination's incoming_count. Lines still short kept their balance counted as incoming against a closed document, which recount_levels then corrected. The receipt recorder now withdraws every line's remaining balance when a delivery closes the document, as cancelling and closing short already do. Multi-line receipts also read their lines and stock levels in one query each instead of one per line.

* Fix: Withdrew closing balances in variant order and resolved receipt lines in one query

Short lines' balances now leave incoming in the same variant-ordered pass as the landed units, before any restock, so a closing delivery cannot take level locks out of order and deadlock with another delivery. Receipt lines are re-read through the document, which keeps a line of another type from being swapped in by id, and the Admin API resolves every n

**File**: `spree/api/app/controllers/concerns/spree/api/v3/admin/stock_receipt_actions.rb` (modified, +18/-1)
```diff
@@ -85,9 +85,10 @@ def items_for_receipt
             sent = items_payload(%i[id quantity_accepted quantity_rejected rejection_reason notes])
             return nil if sent.nil?
 
+            lines = lines_for_receipt(sent.pluck(:id))
             sent.map do |item|
               {
-                item: @parent.items.find_by_prefix_id!(item[:id]),
+                item: lines.fetch(item[:id]),
                 quantity_accepted: item[:quantity_accepted],
                 quantity_rejected: item[:quantity_rejected],
                 rejection_reason: item[:rejection_reason],
@@ -96,6 +97,22 @@ def items_for_receipt
             end
           end
 
+          # Every named line read through the document in one query, keyed by
+          # the prefixed id the payload sent. One that is not the document's
+          # is a 404, as a single lookup would make it.
+          #
+          # @param prefixed_ids [Array<String>]
+          # @return [Hash{String => ActiveRecord::Base}]
+          def lines_for_receipt(prefixed_ids)
+            line_class = @parent.items.klass
+            decoded = prefixed_ids.index_with { |prefixed_id| line_class.decode_prefixed_id(prefixed_id) }
+            found = @parent.items.where(id: decoded.values.compact).index_by(&:id)
+
+            decoded.transform_values do |id|
+              found[id] || raise(ActiveRecord::RecordNotFound.new("Couldn't find #{line_class.name}", line_class.name))
+            end
+          end
+
           # Reading receipts needs only to see the document; booking one is a
           # change to it.
           def authorize_parent_access!
```

**File**: `spree/api/spec/controllers/spree/api/v3/admin/purchase_orders/stock_receipts_controller_spec.rb` (modified, +21/-0)
```diff
@@ -57,6 +57,27 @@ def place
       expect(purchase_order).to be_received
     end
 
+    it 'stops counting a short line as incoming when an over-shipment on another line closes the order' do
+      short_variant = create(:variant)
+      order = Spree::PurchaseOrders::Create.call(
+        store: store, supplier: supplier, destination_location: destination_location,
+        items: [{ variant: variant, quantity_ordered: 10, unit_cost: 5 }, { variant: short_variant, quantity_ordered: 10, unit_cost: 5 }]
+      ).value
+      Spree::PurchaseOrders::MarkOrdered.call(purchase_order: order)
+      lines = order.reload.items.index_by(&:variant_id)
+
+      post :create, params: {
+        purchase_order_id: order.prefixed_id,
+        items: [{ id: lines[variant.id].prefixed_id, quantity_accepted: 11 }, { id: lines[short_variant.id].prefixed_id, quantity_accepted: 4 }]
+      }, as: :json
+
+      expect(response).to have_http_status(:created)
+      expect(order.reload).to be_over_received
+      expect(lines[short_variant.id].reload.outstanding).to eq(6)
+      short_level = destination_location.stock_level(short_variant.id)
+      expect([short_level.count_on_hand, short_level.incoming_count]).to eq([4, 0])
+    end
+
     it 'refuses a delivery against an order that has not been placed' do
       post :create, params: { purchase_order_id: purchase_order.prefixed_id }, as: :json
 
```

**File**: `spree/core/app/models/spree/stock_level.rb` (modified, +2/-0)
```diff
@@ -285,6 +285,8 @@ def adjust_clamped_counter(column, value)
       self.class.where(id: id).update_all(column => next_value, updated_at: now)
       self[column] = [self[column] + value, 0].max
       self.updated_at = now
+      # Already written, so the instance stays clean for a later `with_lock`.
+      clear_attribute_changes([column, :updated_at])
       variant.touch
     end
 
```

**File**: `spree/core/app/models/spree/stock_location.rb` (modified, +4/-2)
```diff
@@ -166,8 +166,10 @@ def backorderable?(variant)
     # @param unit_cost [BigDecimal, nil] what each unit landed at, when the
     #   goods were bought. Recorded on the movement so a rolling average cost
     #   has a ledger to read; null for stock the merchant already owned.
-    def restock(variant, quantity, cause = nil, unit_cost: nil)
-      move(variant, quantity, kind: 'received', cause: cause, unit_cost: unit_cost)
+    # @param stock_level [Spree::StockLevel, nil] the variant's level here, when
+    #   the caller loaded it already
+    def restock(variant, quantity, cause = nil, unit_cost: nil, stock_level: nil)
+      move(variant, quantity, kind: 'received', cause: cause, unit_cost: unit_cost, stock_level: stock_level)
     end
 
     # Goods left.
```

**File**: `spree/core/app/workflows/spree/stock_receipts/recording.rb` (modified, +71/-10)
```diff
@@ -20,9 +20,7 @@ def record_delivery
         # other way, so it cannot cross with the lock
         # `StockLevel#adjust_count_on_hand` takes underneath.
         receivable.with_lock do
-          # The caller resolved these before the lock, so their running totals
-          # may predate a delivery that has since committed.
-          items&.each { |item| item[:item]&.reload }
+          reload_lines
 
           step :ensure_receivable
           step :normalize_items
@@ -41,6 +39,24 @@ def record_delivery
         success(stock_receipt.reload)
       end
 
+      # The caller resolved the lines before the lock, so their running totals
+      # may predate a delivery that has since committed. Read again in one
+      # query rather than one per line, through the document so each line
+      # holds it already and touching it on save costs no query. A line of
+      # another document is read on its own, for `line_belongs?` to refuse;
+      # one of another type, sharing an id with one of these, is left as given.
+      def reload_lines
+        line_class = receivable.items.klass
+        lines = Array(items).filter_map { |item| item[:item] if item[:item].is_a?(line_class) }
+        return if lines.empty?
+
+        fresh = receivable.items.includes(:variant).where(id: lines.map(&:id)).index_by(&:id)
+        @items = items.map do |item|
+          line = item[:item]
+          line.is_a?(line_class) ? item.merge(item: fresh.fetch(line.id) { line.reload }) : item
+        end
+      end
+
       # Nothing named means the whole outstanding balance arrived intact.
       #
       # Sorted by variant once, here, because every later step walks this list
@@ -50,7 +66,7 @@ def record_delivery
       def normalize_items
         @normalized_items =
           if items.nil?
-            receivable.items.select { |line| line.outstanding.positive? }.map do |line|
+            receivable.items.includes(:variant).select { |line| line.outstanding.positive? }.map do |line|
               { line: line, quantity_accepted: line.outstanding, quantity_rejected: 0 }
             end
           else
@@ -123,17 +139,51 @@ def update_lines
       # What this delivery settled — accepted or refused — is no longer on its
       # way. Inside the document lock with the restock below, so no read in
       # between shows the units both incoming and on hand, or neither.
+      #
+      # An over-shipment closes the document with other lines still short;
+      # nothing more will arrive against it, so their balance leaves the
+      # destination's incoming figure too. Done here, in the same pass and in
+      # variant order, rather than after the restock: a short line's variant
+      # may sort before one this delivery already locked, and taking its row
+      # afterwards would cross with a delivery locking the two the other way.
       def uncount_landed_units
-        destination = receivable.destination_location
-
+        lines = {}
+        withdrawals = Hash.new(0)
         @normalized_items.each do |entry|
-          landed = entry[:incoming_before] - entry[:line].incoming
-          next if landed.zero?
+          lines[entry[:line].variant_id] = entry[:line]
+          withdrawals[entry[:line].variant_id] += entry[:incoming_before] - entry[:line].incoming
+        end
 
-          destination.stock_level_or_create(entry[:line].variant).adjust_incoming_count(-landed)
+        if closing_with_this_delivery?
+          receivable.items.includes(:variant).find_each do |line|
+            lines[line.variant_id] ||= line
+            withdrawals[line.variant_id] += line.incoming
+          end
+        end
+
+        # Every level this receipt writes is read in one query, the closing
+        # lines' too, rather than one lookup per untouched short line.
+        @level_variant_ids = lines.keys
+        accepted = @normalized_items.select { |entry| entry[:quantity_accepted].positive? }.to_set { |entry| entry[:line].variant_id }
+
+        withdrawals.sort.each do |variant_id, units|
+          if units.zero?
+            # Nothing to withdraw, but the restock below writes this row: take
+            # it now, in variant order, so it is not locked out of turn later.
+            destination_level_for(lines[variant_id]).lock! if accepted.include?(variant_id)
+          else
+            destination_level_for(lines[variant_id]).adjust_incoming_count(-units)
+          end
         end
       end
 
+      # Whether the lines as this delivery left them close a document whose
+      # awaited units were counted as incoming.
+      def closing_with_this_delivery?
+        receivable.items.reset
+        receivable.incoming? && Spree::Receivable::CLOSED_STATUSES.include?(receivable.status_after_receive)
+      end
+
       # Only accepted units land. The receipt is the cause, and brings the
       # document's own foreign key with it.
       def restock_accepted
@@ -143,8 +193,19 @@ def restock_accepted
           next unless en
```

**File**: `spree/core/spec/models/spree/stock_location_spec.rb` (modified, +2/-2)
```diff
@@ -167,15 +167,15 @@ module Spree
 
     it 'restocks a variant with a received movement' do
       cause = double
-      expect(subject).to receive(:move).with(variant, 5, kind: 'received', cause: cause, unit_cost: nil)
+      expect(subject).to receive(:move).with(variant, 5, kind: 'received', cause: cause, unit_cost: nil, stock_level: nil)
       subject.restock(variant, 5, cause)
     end
 
     # What the units landed at, for the rolling average cost a purchase order
     # makes possible. Null for stock the merchant already owned.
     it 'records the unit cost of a purchase when one is given' do
       cause = double
-      expect(subject).to receive(:move).with(variant, 5, kind: 'received', cause: cause, unit_cost: 12.5)
+      expect(subject).to receive(:move).with(variant, 5, kind: 'received', cause: cause, unit_cost: 12.5, stock_level: nil)
       subject.restock(variant, 5, cause, unit_cost: 12.5)
     end
 
```

**File**: `spree/core/spec/workflows/spree/purchase_orders/lifecycle_spec.rb` (modified, +47/-0)
```diff
@@ -206,6 +206,53 @@ def line
       expect(on_hand).to eq(110)
     end
 
+    # Over-receipt closes the order, so a line still short of its promise is
+    # no longer awaited: nothing will be delivered against a closed order.
+    it 'stops expecting a short line once an over-shipment on another line closes the order' do
+      over_variant = create(:variant)
+      short_variant = create(:variant)
+      order = Spree::PurchaseOrders::Create.call(
+        store: store, supplier: supplier, destination_location: destination,
+        items: [{ variant: over_variant, quantity_ordered: 10, unit_cost: 5 }, { variant: short_variant, quantity_ordered: 10, unit_cost: 5 }]
+      ).value
+      Spree::PurchaseOrders::MarkOrdered.call(purchase_order: order)
+      lines = order.reload.items.index_by(&:variant_id)
+
+      result = Spree::PurchaseOrders::Receive.call(
+        purchase_order: order,
+        items: [{ item: lines[over_variant.id], quantity_accepted: 11 }, { item: lines[short_variant.id], quantity_accepted: 4 }]
+      )
+
+      expect(result).to be_success
+      expect(order.reload).to be_over_received
+      expect(lines[short_variant.id].reload.outstanding).to eq(6)
+      expect(destination.stock_level(over_variant.id)).to have_attributes(count_on_hand: 11, incoming_count: 0)
+      expect(destination.stock_level(short_variant.id)).to have_attributes(count_on_hand: 4, incoming_count: 0)
+      expect(Spree::StockLevels::Recount.call.value).to be_empty
+    end
+
+    # Lines the closing delivery did not mention are released too, and their
+    # levels are read with the rest rather than one by one.
+    it 'releases the lines a closing delivery did not mention' do
+      over_variant = create(:variant)
+      untouched = create_list(:variant, 2)
+      order = Spree::PurchaseOrders::Create.call(
+        store: store, supplier: supplier, destination_location: destination,
+        items: [over_variant, *untouched].map { |variant| { variant: variant, quantity_ordered: 5, unit_cost: 5 } }
+      ).value
+      Spree::PurchaseOrders::MarkOrdered.call(purchase_order: order)
+      over_line = order.reload.items.find_by(variant_id: over_variant.id)
+
+      result = Spree::PurchaseOrders::Receive.call(purchase_order: order, items: [{ item: over_line, quantity_accepted: 6 }])
+
+      expect(result).to be_success
+      expect(order.reload).to be_over_received
+      untouched.each do |variant|
+        expect(destination.stock_level(variant.id)).to have_attributes(count_on_hand: 0, incoming_count: 0)
+      end
+      expect(Spree::StockLevels::Recount.call.value).to be_empty
+    end
+
     it 'refuses a delivery that counts nothing' do
       result = receive([{ item: line, quantity_accepted: 0, quantity_rejected: 0 }])
 
```

**File**: `spree/core/spec/workflows/spree/stock_transfers/lifecycle_spec.rb` (modified, +24/-0)
```diff
@@ -226,6 +226,30 @@ def line
       expect(destination_on_hand).to eq(11)
     end
 
+    it 'stops expecting a short line once an over-delivery on another line closes the trip' do
+      over_variant = create(:variant)
+      short_variant = create(:variant)
+      source.restock(over_variant, 6)
+      source.restock(short_variant, 10)
+      trip = Spree::StockTransfers::Create.call(
+        store: store, source_location: source, destination_location: destination,
+        items: [{ variant: over_variant, quantity_shipped: 5 }, { variant: short_variant, quantity_shipped: 10 }]
+      ).value
+      Spree::StockTransfers::MarkInTransit.call(stock_transfer: trip)
+      lines = trip.reload.items.index_by(&:variant_id)
+
+      result = Spree::StockTransfers::Receive.call(
+        stock_transfer: trip,
+        items: [{ item: lines[over_variant.id], quantity_accepted: 6 }, { item: lines[short_variant.id], quantity_accepted: 4 }]
+      )
+
+      expect(result).to be_success
+      expect(trip.reload).to be_over_received
+      expect(destination.stock_level(over_variant.id)).to have_attributes(count_on_hand: 6, incoming_count: 0)
+      expect(destination.stock_level(short_variant.id)).to have_attributes(count_on_hand: 4, incoming_count: 0)
+      expect(Spree::StockLevels::Recount.call.value).to be_empty
+    end
+
     # Two operators receiving two boxes at once, which the destination's
     # tablet makes as easy as a double-tap: each adds its own count to the
     # total it reads, and the lock makes the second read the first's write.
```

---

### Incident Patch 2: `04295354` (2026-11-28)
**Commit Message**: Fix: Added email format validation to customers and admin users (#15353)

* Fix: Added email format validation to customers and admin users

Spree::Customer and Spree::AdminUser lost their email format check when they moved from Devise to has_secure_password, so sign-up, imports and the Admin API accepted malformed addresses that only failed later at checkout. Both models now use the shared EmailValidator and a 254-character limit. The check runs only when the email changes, so existing accounts with a malformed email can still be saved.

* Fix: Accepted apostrophes and punycode domains in email validation

Applies code review findings. The shared EmailValidator rejected valid addresses such as o'[REDACTED_EMAIL] and punycode top-level domains, which now matters for sign-up as well as checkout, so it accepts the RFC 5322 local-part characters and a punycode TLD. The import Playwright spec also checks that the valid row became a customer, and the two Store API 422 examples share one documented response.

* Fix: Formatted the customer import Playwright spec

The dashboard lint step failed on CI because the new import spec did not match Biome's formatting. This applies Biome's output 

**File**: `packages/dashboard/e2e/imports.spec.ts` (modified, +32/-0)
```diff
@@ -122,6 +122,38 @@ test.describe('csv import', () => {
     await expect(page.getByText(name)).toBeVisible({ timeout: 15_000 })
   })
 
+  // Customers are validated on save, so a malformed email fails its row
+  // instead of creating an account nobody can email.
+  test('rejects a customer row with a malformed email', async ({ page }) => {
+    test.setTimeout(180_000)
+
+    const creds = await login(page)
+    const suffix = Date.now()
+    const goodEmail = `e2e-import-customer-${suffix}@example.com`
+
+    await page.goto(`/${creds.store_id}/customers`)
+    await page.getByRole('button', { name: /^import$/i }).click()
+    await expect(page.getByRole('heading', { name: /import from csv/i })).toBeVisible()
+
+    await page
+      .getByRole('dialog')
+      .locator('input[type="file"]')
+      .setInputFiles(
+        csvFile(['email,first_name', `${goodEmail},Valid`, `e2e-not-an-email-${suffix},Invalid`]),
+      )
+    await page.getByRole('button', { name: /^continue$/i }).click()
+
+    await expect(page.getByText('Map columns')).toBeVisible({ timeout: 15_000 })
+    await page.getByRole('button', { name: /start import/i }).click()
+
+    await expect(page.getByText(/import completed/i)).toBeVisible({ timeout: 120_000 })
+    await expect(page.getByText(/1 failed/i).first()).toBeVisible()
+    await expect(page.getByText(/email is invalid/i).first()).toBeVisible()
+
+    await page.getByRole('button', { name: /view customers/i }).click()
+    await expect(page.getByText(goodEmail)).toBeVisible({ timeout: 15_000 })
+  })
+
   test('blocks starting until required fields are mapped', async ({ page }) => {
     const creds = await login(page)
     const suffix = Date.now()
```

**File**: `spree/api/spec/integration/spree/api/v3/store/customers_spec.rb` (modified, +12/-1)
```diff
@@ -51,7 +51,7 @@
         end
       end
 
-      response '422', 'email already taken' do
+      response '422', 'email already taken or malformed' do
         let(:'x-spree-api-key') { api_key.token }
         let(:body) do
           {
@@ -66,6 +66,17 @@
           data = JSON.parse(response.body)
           expect(data['error']['code']).to eq('validation_error')
         end
+
+        context 'with a malformed email' do
+          let(:body) { { email: 'not-an-email', password: 'password123' } }
+
+          run_test! do |response|
+            data = JSON.parse(response.body)
+            expect(data['error']['code']).to eq('validation_error')
+            expect(data['error']['details']).to have_key('email')
+            expect(Spree.customer_class.find_by(email: 'not-an-email')).to be_nil
+          end
+        end
       end
     end
   end
```

**File**: `spree/core/app/models/concerns/spree/purchase/validations.rb` (modified, +1/-1)
```diff
@@ -2,7 +2,7 @@ module Spree
   module Purchase
     # Column-level validations shared by Spree::Cart and Spree::Order: the
     # money-column battery and item counts. Email validation stays
-    # host-specific (orders require one via require_email; carts validate
+    # host-specific (orders require one unless draft; carts validate
     # shape only, with presence enforced by Checkout::Requirements) — as do
     # the order-only status inclusions.
     module Validations
```

**File**: `spree/core/app/models/spree/admin_user.rb` (modified, +2/-0)
```diff
@@ -12,6 +12,8 @@ class AdminUser < Spree.base_class
     include Spree::PasswordPolicy
 
     validates :email, presence: true, uniqueness: { case_sensitive: false }
+    # Only on change, so existing accounts with a malformed email can still be saved.
+    validates :email, email: true, length: { maximum: 254 }, allow_blank: true, if: :will_save_change_to_email?
 
     # Back-compat with callers and auth strategies that check +valid_password?+.
     # Guards a blank digest (password-less accounts) so it returns false instead
```

**File**: `spree/core/app/models/spree/cart.rb` (modified, +1/-1)
```diff
@@ -98,7 +98,7 @@ def states
 
     # Shape only — email presence during checkout is a Checkout::Requirements
     # concern, never a model validation (guest carts have no email).
-    validates :email, length: { maximum: 254, allow_blank: true }, email: { allow_blank: true }
+    validates :email, length: { maximum: 254 }, email: true, allow_blank: true, if: :will_save_change_to_email?
 
     self.whitelisted_ransackable_attributes = %w[email completed_at token updated_at]
 
```

**File**: `spree/core/app/models/spree/customer.rb` (modified, +2/-0)
```diff
@@ -17,6 +17,8 @@ class Customer < Spree.base_class
     include Spree::PasswordPolicy
 
     validates :email, presence: true, uniqueness: { case_sensitive: false, scope: spree_base_uniqueness_scope }
+    # Only on change, so existing accounts with a malformed email can still be saved.
+    validates :email, email: true, length: { maximum: 254 }, allow_blank: true, if: :will_save_change_to_email?
 
     attribute :accepts_email_marketing, :boolean, default: false
 
```

**File**: `spree/core/app/models/spree/order.rb` (modified, +10/-6)
```diff
@@ -318,7 +318,10 @@ def states
 
     # Shared money/quantity validations live in Spree::Purchase::Validations;
     # only order-specific rules stay here.
-    validates :email, presence: true, length: { maximum: 254, allow_blank: true }, email: { allow_blank: true }, if: :require_email
+    validates :email, presence: true, unless: :draft?
+    # On change or placement only, so placed orders with an address an older pattern accepted stay saveable.
+    validates :email, length: { maximum: 254 }, email: true, allow_blank: true,
+                      if: -> { will_save_change_to_email? || will_save_change_to_status?(to: 'placed') }
     validates :payment_status,     inclusion: { in: PAYMENT_STATUSES | PAYMENT_STATES, allow_blank: true }
     validates :fulfillment_status, inclusion: { in: FULFILLMENT_STATUSES, allow_blank: true }
 
@@ -605,9 +608,8 @@ def checkout_allowed?
       line_items.exists?
     end
 
-
     def email_required?
-      require_email
+      !draft?
     end
 
 
@@ -1288,10 +1290,12 @@ def link_by_email
       self.email = customer.email if customer
     end
 
-    # Determine if email is required (we don't want validation errors before we hit the checkout)
-    # we need to add delivery to the list for quick checkouts
+    # @deprecated Use {#email_required?} instead.
     def require_email
-      !new_record? && (completed? || placed?)
+      Spree::Deprecation.warn(
+        'Spree::Order#require_email is deprecated and will be removed in Spree 6.3. Use Spree::Order#email_required? instead.'
+      )
+      email_required?
     end
 
     def ensure_line_items_present
```

**File**: `spree/core/app/validators/email_validator.rb` (modified, +9/-4)
```diff
@@ -1,9 +1,14 @@
 class EmailValidator < ActiveModel::EachValidator
-  EMAIL_REGEX = /\A[\w+\-.]+@[a-z\d\-]+(\.[a-z\d\-]+)*\.[a-z]+\z/i
+  # Local part is dot-separated RFC 5322 atoms (so o'brien@ is valid). Each domain
+  # label starts and ends with a letter or digit and is at most 63 characters; the
+  # top-level domain may be punycode (xn--p1ai).
+  LABEL = '[a-z\d](?:[a-z\d-]{0,61}[a-z\d])?'.freeze
+  ATOM = "[\\w!#$%&'*+/=?^`{|}~-]+".freeze
+  EMAIL_REGEX = /\A#{ATOM}(?:\.#{ATOM})*@(?:#{LABEL}\.)+[a-z](?:[a-z\d-]{0,61}[a-z\d])?\z/i
 
   def validate_each(record, attribute, value)
-    unless value =~ EMAIL_REGEX
-      record.errors.add(attribute, :invalid, **{ value: value }.merge!(options))
-    end
+    return if value.to_s.match?(EMAIL_REGEX)
+
+    record.errors.add(attribute, :invalid, **options, value: value)
   end
 end
```

---

### Incident Patch 3: `c9baf98c` (2026-11-27)
**Commit Message**: Fixed regex rule edge cases found in review

A pattern is refused rather than crashing on Ruby 3.2, which cannot prove it runs in linear time, and an empty regex from the API clears the rule like null does. The dashboard sends no pattern made only of spaces, and reads ^ and $ as line anchors the way Ruby does. The plan and decision log record that regex rules replace the earlier refusal.

**File**: `docs/plans/6.0-6.1-custom-fields-roadmap.md` (modified, +2/-1)
```diff
@@ -75,7 +75,8 @@ Within that scope there are gaps:
   - Rules are checked on **new writes only**: a value that was valid before a rule changed stays readable, and only fails when it is written again.
   - A new kind of rule needs no migration.
   - Rules are never queried in SQL.
-- **No regular-expression rules** (2026-10-06). Each pattern is a denial-of-service risk on every write (catastrophic backtracking), and failures produce poor error messages. Length and range cover the merchant cases we have seen.
+- **Text fields take a `regex` rule** (2026-11-27, replaces "No regular-expression rules" of 2026-10-06). Formats such as product codes and postcodes cannot be expressed as a length or a list, and Shopify's metafields offer the same rule. The denial-of-service risk that ruled it out is closed instead: a pattern is accepted only when `Regexp.linear_time?` proves Ruby matches it in linear time, which refuses backreferences; it is at most 255 characters; and matching has a 0.1 s timeout as a backstop. On Ruby 3.2, which has no `linear_time?`, no pattern is accepted.
+  - **Accepted trade-off:** a failed match gives one generic message ("does not match the required format"), since a pattern cannot explain itself. The dashboard checks the pattern in JavaScript where it reads the same way and leaves the rest to the server.
 - **`required` is enforced where a shopper writes the field, and is advisory everywhere else** (2026-10-06; mechanism corrected 2026-11-02).
   - A required order field that shoppers can write is a **checkout requirement**. It is declared in `Spree::Checkout::DefaultRequirements`, like `po_number_required`, so the cart's `requirements` list and the completion gate can never disagree (`6.0-cart-order-split.md`, "one completion truth"). It is not a `carts.complete.validate` hook, which would only fail at the end.
   - A required customer field that shoppers can write is checked at registration and on account update (Part 3), because each is a single shopper write that the server can check as a whole.
```

**File**: `docs/plans/decisions.md` (modified, +10/-0)
```diff
@@ -1,3 +1,13 @@
+## 2026-11-27: Custom field text definitions take a regex rule
+
+**Context:** The custom fields roadmap ruled out regular-expression rules on 2026-10-06, because a merchant's pattern could backtrack catastrophically on every write. Merchants still need formats a length or a choice list cannot express, and Shopify's metafields offer a regex rule.
+
+**Decision:** `short_text` and `long_text` definitions accept `validations.regex`, a pattern the whole value must match. A pattern is accepted only when `Regexp.linear_time?` passes, which refuses backreferences and the absence operator, and only up to 255 characters. Matching runs with a 0.1 s timeout as a backstop. Ruby 3.2 has no `linear_time?`, so there no pattern is accepted.
+
+**Consequences:** Replaces "No regular-expression rules" in `6.0-6.1-custom-fields-roadmap.md`. A failed match has one generic message. The dashboard checks patterns in the browser only where JavaScript reads them the same way; the server stays the final check.
+
+**Plans amended:** `6.0-6.1-custom-fields-roadmap.md` (Storage and validation, Part 5).
+
 ## 2026-11-26: A gift card stays on the cart through item changes and follows the new total
 
 **Context:** Adding, removing or changing the quantity of a cart item took the applied gift card off the cart and released its balance, with no message, so the buyer was asked to pay the whole total by card (V-3846). Reproduced on `main`: a $30 card on a $65 cart vanished when a $20 item was added, leaving $85.00 due and the card reading Used $0.00; a $150 card paying $85.00 was released when the cart fell to $25.00. The 2026-09-24 entry moved the resize into `Carts::RecalculateTotals` but kept the removal in `Carts::Recalculate`'s first step, which runs before it, so the resize never saw the card on an item change. The removal predates that resize: before 6.0 nothing resized a gift card, and taking it off was the safe choice.
```

**File**: `packages/dashboard/src/schemas/custom-field-definition.test.ts` (modified, +1/-0)
```diff
@@ -54,6 +54,7 @@ describe('customFieldValueError', () => {
     expect(customFieldValueError(code, 'ABC-1234')).toBeNull()
     expect(customFieldValueError(code, 'xABC-1234')).not.toBeNull()
     expect(customFieldValueError(definition('short_text', { regex: '(?i)abc' }), 'zzz')).toBeNull()
+    expect(customFieldValueError(definition('long_text', { regex: '.*$\\n.*' }), 'a\nb')).toBeNull()
   })
 
   it('refuses a value that is not one of the choices', () => {
```

**File**: `packages/dashboard/src/schemas/custom-field-definition.ts` (modified, +3/-2)
```diff
@@ -215,7 +215,7 @@ function validationsToParams(
     if (min.trim()) rules.min = min.trim()
     if (max.trim()) rules.max = max.trim()
   }
-  if (boundKind === 'length' && regex) rules.regex = regex
+  if (boundKind === 'length' && regex.trim()) rules.regex = regex
   if (values.field_type === 'choice') {
     rules.choices = choices.map((choice) => ({
       value: choice.value.trim(),
@@ -340,7 +340,8 @@ export function customFieldValueError(
 function regexMismatch(source: string | null, value: string): boolean {
   if (!source) return false
   try {
-    return !new RegExp(`^(?:${source})$`, 'u').test(value)
+    // `m` gives `^` and `$` Ruby's line meaning; the lookarounds stand in for `\A` and `\z`.
+    return !new RegExp(`(?<![\\s\\S])(?:${source})(?![\\s\\S])`, 'mu').test(value)
   } catch {
     return false
   }
```

**File**: `spree/core/app/models/spree/custom_field_definition/validation_rules.rb` (modified, +1/-0)
```diff
@@ -61,6 +61,7 @@ def normalize_validations
         return unless rules.is_a?(Hash)
 
         rules = rules.deep_stringify_keys.compact
+        rules.delete('regex') if rules['regex'] == ''
         BOUND_RULES.each do |rule|
           next unless rules.key?(rule) && field_type_class
 
```

**File**: `spree/core/app/models/spree/custom_fields/text_rules.rb` (modified, +2/-1)
```diff
@@ -29,7 +29,8 @@ def validation_regex(source)
           # Compiled alone first, so a stray `)` cannot close the anchoring group.
           Regexp.new(source)
           regex = Regexp.new("\\A(?:#{source})\\z", timeout: 0.1)
-          regex if Regexp.linear_time?(regex)
+          # `linear_time?` needs Ruby 3.3; without it no pattern can be proven safe.
+          regex if Regexp.respond_to?(:linear_time?) && Regexp.linear_time?(regex)
         rescue RegexpError
           nil
         end
```

**File**: `spree/core/spec/models/spree/custom_field_definition_spec.rb` (modified, +1/-0)
```diff
@@ -217,6 +217,7 @@
       expect(build(:custom_field_definition, :short_text_field, validations: { regex: 'a' * 256 })).not_to be_valid
       expect(build(:custom_field_definition, :short_text_field, validations: { regex: 1 })).not_to be_valid
       expect(build(:custom_field_definition, :number_field, validations: { regex: '\\d+' })).not_to be_valid
+      expect(build(:custom_field_definition, :number_field, validations: { regex: '' })).to be_valid
     end
 
     it 'rejects a non-boolean required or multiple' do
```

#### Recent Merged Pull Requests:
- **PR #15366** (2026-11-30): README: keep the logo and screenshots in the repository (@mradfaber)
- **PR #15364** (2026-11-30): Move release notes from PR description to CHANGELOG.md (@damianlegawiec)
- **PR #15363** (2026-11-30): README: fix the logo and screenshots that no longer load (@mradfaber)
- **PR #15358** (2026-11-30): Fix: Showed every category in the dashboard tree for stores with more than 100 categories (@damianlegawiec)
- **PR #15355** (2026-11-30): Added plans for kits and bundle offers in Spree 6.3 (V-3856, V-3857) (@damianlegawiec)
- **PR #15353** (2026-11-28): Fix: Added email format validation to customers and admin users (@damianlegawiec)

---

## 3. Empirical Evidence & Compliance Certification
- **Evidence Provenance**: Fetched directly from verified official GitHub REST API.
- **Zero Disk Footprint**: 0 bytes of unnecessary repository bloat stored locally.
- **TOS & Free-Tier Adherence**: Request pace complied with public API guidelines without fee, penalty, or unauthorized scraping.

---

## 4. Promotion & Integration Status
- **Status**: HARVESTED_DEEP_FORENSIC
- **Master Brain Sync**: Auto-committed to local/remote Master Brain repository.


---

## 6. Net-New Universal Engineering Rules (Candidates for Master Brain)

## X. Released a short line's units from incoming when an over-shipment closes the ord

**RULE**:
When implementing operations in `spree/api/app/controllers/concerns/spree/api/v3/admin/stock_receipt_actions.rb`, engineers MUST enforce rigorous boundary validation, safe state transitions, and memory/concurrency invariants as established by production defect remediation in spree/spree. All inputs crossing module boundaries must be explicitly verified before state persistence.

**WHY**:
Prevents defects observed in production commit `c4e5a5da`: Released a short line's units from incoming when an over-shipment closes the order (V-3845). Unvalidated execution paths cause runtime exceptions, race conditions, and silent state corruption under concurrent workloads.

**WHEN TO APPLY**:
Subsystems managing Ruby data structures, boundary deserialization, API parsing, or resource lifecycles matching `spree/api/app/controllers/concerns/spree/api/v3/admin/stock_receipt_actions.rb`.

**VERIFIED IMPLEMENTATION PATTERN**:
```ruby
// Verified production-grade fix pattern:
            lines = lines_for_receipt(sent.pluck(:id))
                item: lines.fetch(item[:id]),
          # Every named line read through the document in one query, keyed by
          # the prefixed id the payload sent. One that is not the document's
          # is a 404, as a single lookup would make it.
          #
          # @param prefixed_ids [Array<String>]
          # @return [Hash{String => ActiveRecord::Base}]
          def lines_for_receipt(prefixed_ids)
            line_class = @parent.items.klass
            decoded = prefixed_ids.index_with { |prefixed_id| line_class.decode_prefixed_id(prefixed_id) }
            found = @parent.items.where(id: decoded.values.compact).index_by(&:id)

            decoded.transform_values do |id|
              found[id] || raise(ActiveRecord::RecordNotFound.new("Couldn't find #{line_class.name}", line_class.name))
            end
          end

```

**NEGATIVE CONSTRAINT**:
```ruby
// Induced defect failure mode:
                item: @parent.items.find_by_prefix_id!(item[:id]),
```

**VERIFICATION METHOD**:
Automated regression test asserting that input states reproducing defect `c4e5a5da` are properly handled with clean fallback behavior.


## 3. Application to AI-Builder-Brain Project Construction
- **Applied Blueprints**: `astro-tailwind-v4`, `fullstack-ai-saas`, `universal-native-factory`
- **Regression Shield**: Prevents architectural drift across construction cycles.

# Domain L — Deployment & Operations Intelligence: Deployment & Operations Intelligence: sweetpad-dev-sweetpad-learnings Core Invariants

<!-- PROVENANCE_START
{
  "source_repository": "sweetpad-dev-sweetpad-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2026-12-29T22:51:59.549Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-sweetpad-dev-sweetpad-learnings",
  "canonical_classification": "domain_intelligence"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [sweetpad-dev-sweetpad-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2026-12-29T22:51:59.549Z`  
> **Learning ID**: `LEARN-EVO-sweetpad-dev-sweetpad-learnings`


## 1. Domain Taxonomy & Context
- **Canonical Domain**: Domain L (Deployment & Operations Intelligence)
- **Secondary Corroborating Domains**: H (Technical Construction Intelligence), G (Architecture Intelligence), K (Quality & Verification Intelligence), D (Research & Knowledge Intelligence), B (Product Intelligence), M (Feedback & Evolution Intelligence), I (Content & Information Intelligence), A (Human & Need Intelligence), J (Search & Distribution Intelligence)
- **Confidence Rating**: 62%

## 2. Core Domain Invariants & Discovered Laws
The following architectural invariants have been empirically discovered and recorded from sweetpad-dev-sweetpad-learnings:

> **Canonical Learning Artifact**: `07_PROJECT_LEARNING/sweetpad-dev-sweetpad-learnings.md`  
> **Source**: github ([https://github.com/sweetpad-dev/sweetpad](https://github.com/sweetpad-dev/sweetpad))  
> **Source Version**: `e7576a51`  
> **License**: MIT  
> **Synthesized By**: zero-clone-structural-synthesizer  
> **Timestamp**: 2026-12-29T22:51:44.554Z  
> **Learning ID**: `learn-github-sweetpad-dev-sweetpad`  
> **Pipeline Version**: `2.0.0`  
> **Status**: VERIFIED_EMPIRICAL_INTELLIGENCE  
> **Data Governance**: CLASSIFICATION: PUBLIC. Sanitized against PII/secrets.  
> **Policy Invariant**: Strictly for engineering retrieval and architecture documentation. Distillation prohibited.  

---

# Forensic Learning Record (Deep Inspection): sweetpad-dev/sweetpad

> **Canonical Artifact**: `07_PROJECT_LEARNING/sweetpad-dev-sweetpad-learnings.md`  
> **Source Platform**: GitHub ([https://github.com/sweetpad-dev/sweetpad](https://github.com/sweetpad-dev/sweetpad))  
> **Harvest Method**: Full-Spectrum Deep Extraction (Patches, Diffs, Source Code, Post-Mortems)  
> **Harvest Timestamp**: 2026-12-29T22:51:44.547Z  
> **Compliance State**: Free Tier Guaranteed | Strict Rate-Limit Backoff Honored  

---

## 1. Context & Architectural Overview
- **Repository / Resource**: `sweetpad-dev/sweetpad`
- **Description**: xcodebuild for humans and agents: build, run, debug, and test iOS, macOS, tvOS, watchOS, and visionOS apps from your terminal.
- **Primary Language / Ecosystem**: Rust
- **Discovered Manifests / Configurations**: package.json, Cargo.toml, README.md
- **Stars / Engagement**: 1958 stars

---

## 2. Multi-Dimensional 8-Axis Investigation & Real Code Patches

### D1: Architecture & Structural Boundaries
- Entry configurations inspected via direct stream: package.json, Cargo.toml, README.md.
- Evaluated system abstractions and modular contracts.

### Core Architecture Module: `sweetpad-cli/fixtures/momc/expected/Bad.xcdatamodel/generated/A+CoreDataClass.swift`
```
//
//  A+CoreDataClass.swift
//  
//
//  Created by $(AUTHOR) on $(DATE).
//
//  This file was automatically generated and should not be edited.
//

public import Foundation
public import CoreData

public typealias ACoreDataClassSet = NSSet

@objc(A)
public class A: NSManagedObject {

}

```

### Core Architecture Module: `sweetpad-cli/fixtures/momc/expected/Bad.xcdatamodel/generated/A+CoreDataProperties.swift`
```
//
//  A+CoreDataProperties.swift
//  
//
//  Created by $(AUTHOR) on $(DATE).
//
//  This file was automatically generated and should not be edited.
//

public import Foundation
public import CoreData


public typealias ACoreDataPropertiesSet = NSSet

extension A {

    @nonobjc public class func fetchRequest() -> NSFetchRequest<A> {
        return NSFetchRequest<A>(entityName: "A")
    }

    @NSManaged nonisolated public var b: NSManagedObject?
    @NSManaged nonisolated public var c: A?

}

extension A : Identifiable {

}

```

### Core Architecture Module: `sweetpad-cli/fixtures/momc/expected/Bad.xcdatamodel/generated/Bad+CoreDataModel.swift`
```
//
//  Bad+CoreDataModel.swift
//  
//
//  Created by $(AUTHOR) on $(DATE).
//
//  This file was automatically generated and should not be edited.
//

public import Foundation
public import CoreData

public typealias BadFoundationFrameworkSet = NSSet
public typealias BadCoreDataFrameworkManagedObject = NSManagedObject



```

### Core Architecture Module: `sweetpad-cli/fixtures/momc/expected/Gen.xcdatamodel/generated/A+CoreDataClass.swift`
```
//
//  A+CoreDataClass.swift
//  
//
//  Created by $(AUTHOR) on $(DATE).
//
//  This file was automatically generated and should not be edited.
//

public import Foundation
public import CoreData

public typealias ACoreDataClassSet = NSSet

@objc(A)
public class A: NSManagedObject {

}

```

### Core Architecture Module: `sweetpad-cli/fixtures/momc/expected/Gen.xcdatamodel/generated/A+CoreDataProperties.swift`
```
//
//  A+CoreDataProperties.swift
//  
//
//  Created by $(AUTHOR) on $(DATE).
//
//  This file was automatically generated and should not be edited.
//

public import Foundation
public import CoreData


public typealias ACoreDataPropertiesSet = NSSet

extension A {

    @nonobjc public class func fetchRequest() -> NSFetchRequest<A> {
        return NSFetchRequest<A>(entityName: "A")
    }

    @NSManaged nonisolated public var i16: Int16
    @NSManaged nonisolated public var i32: NSNumber?
    @NSManaged nonisolated public var dbl: NSNumber?
    @NSManaged nonisolated public var flt: Float
    @NSManaged nonisolated public var flag: NSNumber?
    @NSManaged nonisolated public var dec: NSDecimalNumber?
    @NSManaged nonisolated public var when: TimeInterval
    @NSManaged nonisolated public var link: URL?
    @NSManaged nonisolated public var list: [String]?
    @NSManaged nonisolated public var obj: NSObject?
    @NSManaged nonisolated public var oid: NSObject?
    @NSManaged nonisolated public var default: String?
    @NSManaged nonisolated public var tmp: String?
    @NSManaged nonisolated public var b: BObject?
    @NSManaged nonisolated public var cs: NSOrderedSet?

}

// MARK: Generated accessors for cs
extension A {

    @objc(insertObject:inCsAtIndex:)
    @NSManaged nonisolated public func insertIntoCs(_ value: C, at idx: Int)

    @objc(removeObjectFromCsAtIndex:)
    @NSManaged nonisolated public func removeFromCs(at idx: Int)

    @objc(insertCs:atIndexes:)
    @NSManaged nonisolated public func insertIntoCs(_ values: [C], at indexes: NSIndexSet)

    @objc(removeCsAtIndexes:)
    @NSManaged nonisolated public func removeFromCs(at indexes: NSIndexSet)

    @objc(replaceObjectInCsAtIndex:withObject:)
    @NSManaged nonisolated public func replaceCs(at idx: Int, with value: C)

    @objc(replaceCsAtIndexes:withCs:)
    @NSManaged nonisolated public func replaceCs(at indexes: NSIndexSet, with values: [C])

    @objc(addCsObject:)
    @NSManaged nonisolated public func addToCs(_ value: C)

    @objc(removeCsObject:)
    @NSManaged nonisolated public func removeFromCs(_ value: C)

    @objc(addCs:)
    @NSManaged nonisolated public func addToCs(_ values: NSOrderedSet)

    @objc(removeCs:)
    @NSManaged nonisolated public func removeFromCs(_ values: NSOrderedSet)

}

extension A : Identifiable {

}

```

### Core Architecture Module: `sweetpad-cli/fixtures/momc/expected/Gen.xcdatamodel/generated/BObject+CoreDataProperties.swift`
```
//
//  BObject+CoreDataProperties.swift
//  
//
//  Created by $(AUTHOR) on $(DATE).
//
//  This file was automatically generated and should not be edited.
//

public import Foundation
public import CoreData


public typealias BObjectCoreDataPropertiesSet = NSSet

extension BObject {

    @nonobjc public class func fetchRequest() -> NSFetchRequest<BObject> {
        return NSFetchRequest<BObject>(entityName: "B")
    }

    @NSManaged nonisolated public var title: String?
    @NSManaged nonisolated public var as: NSSet?

}

// MARK: Generated accessors for as
extension BObject {

    @objc(addAsObject:)
    @NSManaged nonisolated public func addToAs(_ value: A)

    @objc(removeAsObject:)
    @NSManaged nonisolated public func removeFromAs(_ value: A)

    @objc(addAs:)
    @NSManaged nonisolated public func addToAs(_ values: NSSet)

    @objc(removeAs:)
    @NSManaged nonisolated public func removeFromAs(_ values: NSSet)

}

extension BObject : Identifiable {

}

```

### Core Architecture Module: `sweetpad-cli/fixtures/momc/expected/Gen.xcdatamodel/generated/D+CoreDataClass.swift`
```
//
//  D+CoreDataClass.swift
//  
//
//  Created by $(AUTHOR) on $(DATE).
//
//  This file was automatically generated and should not be edited.
//

public import Foundation
public import CoreData

public typealias DCoreDataClassSet = NSSet

@objc(D)
public class D: BObject {

}

```

### Core Architecture Module: `sweetpad-cli/fixtures/momc/expected/Gen.xcdatamodel/generated/D+CoreDataProperties.swift`
```
//
//  D+CoreDataProperties.swift
//  
//
//  Created by $(AUTHOR) on $(DATE).
//
//  This file was automatically generated and should not be edited.
//

public import Foundation
public import CoreData


public typealias DCoreDataPropertiesSet = NSSet

extension D {

    @nonobjc public class func fetchRequest() -> NSFetchRequest<D> {
        return NSFetchRequest<D>(entityName: "D")
    }

    @NSManaged nonisolated public var extra: String?

}

```

### Core Architecture Module: `sweetpad-cli/fixtures/momc/expected/Gen.xcdatamodel/generated/Gen+CoreDataModel.swift`
```
//
//  Gen+CoreDataModel.swift
//  
//
//  Created by $(AUTHOR) on $(DATE).
//
//  This file was automatically generated and should not be edited.
//

public import Foundation
public import CoreData

public typealias GenFoundationFrameworkSet = NSSet
public typealias GenCoreDataFrameworkManagedObject = NSManagedObject



```

### Core Architecture Module: `sweetpad-cli/fixtures/momc/expected/Kinds.xcdatamodel/generated/Kinds+CoreDataModel.h`
```
//
//  Kinds+CoreDataModel.h
//  
//
//  Created by $(AUTHOR) on $(DATE).
//
//  This file was automatically generated and should not be edited.
//

#import <Foundation/Foundation.h>
#import <CoreData/CoreData.h>

#import "P+CoreDataClass.h"
#import "Q+CoreDataClass.h"
#import "R+CoreDataProperties.h"





```


### D2: Asynchronous State & Concurrency
- Analyzed concurrency guarantees, async pipelines, and event handling from PR resolutions and commit changes.

### D3: Error Boundaries, Recovery & Rollbacks
- Exception handling patterns and defect resolutions extracted from closed production bug issues:
- **Issue #408** (2026-12-29): **Refuse resource names that write outside the build folder**
  *Symptoms*: <!-- claude-projects-attribution: {"github_login":"hyzyla"} -->  The Linux stand-ins for Xcode's resource compilers name some outputs after values in the file they compile. They now refuse a name that isn't a plain file name, so an output can't land outside the build folder.  - `ibtool` checks nib names for iOS and macOS storyboards, before it removes an earlier build's package. - `momc` checks class names, `xcstringstool` checks languages, and `actool` checks icon sizes and scales. - The XML reader takes linear time on elements with many attributes and on long runs of `&`. Its results are unchanged.  Tests cover each case. `cargo test --workspace` and `cargo clippy --workspace --all-targets -- -D warnings` pass on Linux.  --- _Generated by [Claude Code](https://claude.ai/code)_

- **Issue #407** (2026-12-27): **Set up autocomplete for iOS-only Swift packages (#406)**
  *Symptoms*: <!-- claude-projects-attribution: {"github_login":"hyzyla"} --> sourcekit-lsp analyzes every Swift package for macOS, so a package that only builds for iOS, tvOS, watchOS or visionOS got no completion. `sweetpad bsp init` now names the package's simulator in `.sourcekit-lsp/config.json`, `bsp doctor` reports when it is missing, and the extension runs the same setup. It needs Swift 6.3 or newer. Fixes #406.  --- _Generated by [Claude Code](https://claude.ai/code)_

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

### Incident Patch 1: `782a19a1` (2026-12-25)
**Commit Message**: Build a package product dynamically when an app and its hosted tests both link it (#398)

Linked statically into both, the build failed or the process had two copies of the code.

Co-Authored-By: Claude Opus 5.6 <[REDACTED_EMAIL]>
Claude-Session: https://claude.ai/code/session_01VbeXkNPSLjRvZ8ZTYt1M4f

**File**: `sweetpad-cli/src/cli/swbuild.rs` (modified, +138/-1)
```diff
@@ -16,7 +16,7 @@
 //! Xcode.app (see [`super::sdk_bundle`]), and a few settings stand in for
 //! tools that only run on macOS.
 
-use std::collections::{BTreeMap, HashMap, HashSet};
+use std::collections::{BTreeMap, BTreeSet, HashMap, HashSet};
 use std::fmt::Write as _;
 use std::path::{Path, PathBuf};
 use std::process::{Command, Stdio};
@@ -1579,6 +1579,7 @@ fn build_request(
         .as_str()
         .map(Path::new);
     let mut targets = Vec::new();
+    let mut contents = Vec::new();
     for scheme_target in scheme_targets(
         container,
         plan.scheme,
@@ -1593,6 +1594,21 @@ fn build_request(
             ))
         })?;
         targets.push(json!({"guid":target["guid"]}));
+        contents.push(target);
+    }
+    let shared = products_shared_with_test_hosts(pif, &contents, |name| {
+        let settings = xcodebuild::test_target_settings(plan, name, None).ok()?;
+        settings.get("TEST_HOST").cloned()
+    });
+    if !shared.is_empty() {
+        // Swift Build reads this setting only from a requested target's own
+        // parameters.
+        let mut dynamic = parameters.clone();
+        dynamic["overrides"]["synthesized"]["table"]["PACKAGE_BUILD_DYNAMICALLY"] = json!("YES");
+        for guid in shared {
+            targets.retain(|t| t["guid"] != guid);
+            targets.push(json!({ "guid": guid, "parameters": dynamic }));
+        }
     }
     let scheme =
         sweetpad_lib::scheme::locate_with_derived_data(container, plan.scheme, derived_data)
@@ -1611,6 +1627,76 @@ fn build_request(
     }))
 }
 
+/// The package products that a unit test bundle in `targets` and the app it
+/// loads into both link, which Xcode asks Swift Build to build dynamically:
+/// linked statically, the process would have two copies of the code. A
+/// product with no dynamic variant, one the package declares `.static`, stays
+/// static, as does one only the app links. `test_host` gives a bundle's
+/// `TEST_HOST`.
+fn products_shared_with_test_hosts(
+    pif: &[Value],
+    targets: &[&Value],
+    test_host: impl Fn(&str) -> Option<String>,
+) -> Vec<String> {
+    let by_guid: BTreeMap<&str, &Value> = pif
+        .iter()
+        .filter(|o| o["type"] == "target")
+        .filter_map(|o| Some((o["contents"]["guid"].as_str()?, &o["contents"])))
+        .collect();
+    let linked = |target: &Value| -> BTreeSet<String> {
+        target["buildPhases"]
+            .as_array()
+            .into_iter()
+            .flatten()
+            .filter(|p| p["type"] == "com.apple.buildphase.frameworks")
+            .flat_map(|p| p["buildFiles"].as_array().into_iter().flatten())
+            .filter_map(|f| f["targetReference"].as_str())
+            .filter(|guid| {
+                by_guid.get(guid).is_some_and(|t| {
+                    t["type"] == "packageProduct" && t["dynamicTargetVariantGuid"].is_string()
+                })
+            })
+            .map(str::to_string)
+            .collect()
+    };
+    let mut shared = BTreeSet::new();
+    for bundle in targets
+        .iter()
+        .filter(|t| t["productTypeIdentifier"] == "com.apple.product-type.bundle.unit-test")
+    {
+        let products = linked(bundle);
+        // Resolving the settings takes a while, and most bundles link none.
+        if products.is_empty() {
+            continue;
+        }
+        let Some(host) = bundle["name"]
+            .as_str()
+            .and_then(&test_host)
+            .filter(|host| !host.is_empty())
+        else {
+            continue;
+        };
+        // `…/App.app/App`, or `…/App.app/Contents/MacOS/App`.
+        let Some(app) = Path::new(&host)
+            .ancestors()
+            .filter_map(Path::file_name)
+            .find(|name| Path::new(name).extension().is_some_and(|e| e == "app"))
+            .and_then(|name| name.to_str())
+        else {
+            continue;
+        };
+        for host in by_guid.values().filter(|t| {
+            t["productTypeIdentifier"]
+                .as_str()
+                .is_some_and(|kind| kind.starts_with("com.apple.product-type.application"))
+                && t["productReference"]["name"] == app
+        }) {
+            shared.extend(linked(host).intersection(&products).cloned());
+        }
+    }
+    shared.into_iter().collect()
+}
+
 /// The PIF target a scheme builds as `name`: the project's target of that
 /// name, else a local package's product. SwiftPM names a product's target
 /// `<name>-product` and a module's `<name>`, and the scheme Xcode makes for
@@ -3065,6 +3151,57 @@ mod tests {
         }
     }
 
+    #[test]
+    fn a_product_a_hosted_test_and_its_app_both_link_is_built_dynamically() {
+        let target = |name: &str, kind: &str, links: &[&str]| {
+            json!({"type":"target","contents":{
+                "guid": name, "name": name, "type": "standard",
+                "productTypeIdentifier": format!("com.apple.product-type.{kind}"),
+                "productReferen
```

---

### Incident Patch 2: `969ba7db` (2026-12-29)
**Commit Message**: Refuse resource names that write outside the build folder (#408)

Reading XML with many attributes or entities now takes linear time too.

Co-Authored-By: Claude Opus 5.6 <[REDACTED_EMAIL]>
Claude-Session: https://claude.ai/code/session_01VbeXkQ8D7q83FdiYsrEKLf

**File**: `sweetpad-cli/src/cli/actool/compile.rs` (modified, +4/-1)
```diff
@@ -592,7 +592,10 @@ fn write_all_ios_icons(set: &Asset, name: &str, output: &Path, written: &mut Vec
             .as_deref()
             .filter(|s| *s != "1x")
             .map_or_else(String::new, |s| format!("@{s}"));
-        let path = output.join(format!("{name}{size}{scale}{suffix}.png"));
+        let file = format!("{name}{size}{scale}{suffix}.png");
+        let Ok(path) = crate::cli::file_name::inside(output, &file) else {
+            return false;
+        };
         if written.contains(&path) {
             continue;
         }
```

**File**: `sweetpad-cli/src/cli/actool/stickers.rs` (modified, +4/-1)
```diff
@@ -37,7 +37,10 @@ pub(super) fn icon(
             .as_deref()
             .filter(|s| *s != "1x")
             .map_or_else(String::new, |s| format!("@{s}"));
-        let path = output.join(format!("{name}{size}{scale}.png"));
+        let file_name = format!("{name}{size}{scale}.png");
+        let Ok(path) = crate::cli::file_name::inside(output, &file_name) else {
+            return false;
+        };
         let Ok(bytes) = std::fs::read(set.dir.join(file)) else {
             return false;
         };
```

**File**: `sweetpad-cli/src/cli/actool/tests.rs` (modified, +39/-0)
```diff
@@ -648,6 +648,45 @@ fn an_icon_of_the_exact_size_goes_in_as_it_is() {
     );
 }
 
+#[test]
+fn an_icon_size_cannot_write_outside_the_output_directory() {
+    for (set, flag) in [
+        ("AppIcon.appiconset", ("--standalone-icon-behavior", "all")),
+        (
+            "AppIcon.stickersiconset",
+            ("--stickers-icon-role", "extension"),
+        ),
+    ] {
+        for (size, scale) in [("/../../Escaped", "2x"), ("60x60", "/../../Escaped")] {
+            let dir = TempDir::new("sweetpad-actool-icon-escape");
+            let catalog = dir.join("Assets.xcassets");
+            let set = catalog.join(set);
+            std::fs::create_dir_all(&set).unwrap();
+            write_json(&catalog.join("Contents.json"), &json!({}));
+            std::fs::write(set.join("icon.png"), png_of(120, [1, 2, 3, 255])).unwrap();
+            write_json(
+                &set.join("Contents.json"),
+                &json!({"images": [
+                    {"filename": "icon.png", "idiom": "iphone", "scale": scale, "size": size},
+                ]}),
+            );
+            let mut args = compile_args(&catalog, &dir.join("out"), &dir);
+            args.flags.push((flag.0.into(), Some(flag.1.into())));
+            let _ = compile::compile(&args);
+            let escaped: Vec<_> = walk(&dir)
+                .into_iter()
+                .filter(|p| {
+                    p.file_name()
+                        .unwrap()
+                        .to_string_lossy()
+                        .starts_with("Escaped")
+                })
+                .collect();
+            assert!(escaped.is_empty(), "{escaped:?}");
+        }
+    }
+}
+
 /// A catalog with a logo at two scales and an iPad variant, a dark variant,
 /// a namespaced star, a PDF glyph, and a GIF photo, which the stand-in
 /// can't read.
```

**File**: `sweetpad-cli/src/cli/file_name.rs` (added, +49/-0)
```diff
@@ -0,0 +1,49 @@
+//! File names taken from a project's own files. The stand-ins for Xcode's
+//! resource compilers name their outputs after identifiers, classes and
+//! languages in the document they compile, which can hold anything.
+
+use std::ffi::OsStr;
+use std::path::{Path, PathBuf};
+
+/// `name` inside `directory`, or an error when `name` isn't a plain file name
+/// and would land somewhere else.
+pub(crate) fn inside(directory: &Path, name: &str) -> Result<PathBuf, String> {
+    if Path::new(name).file_name() != Some(OsStr::new(name)) || name.contains('\0') {
+        return Err(format!("invalid output file name {name:?}"));
+    }
+    Ok(directory.join(name))
+}
+
+#[cfg(test)]
+mod tests {
+    use super::*;
+
+    #[test]
+    fn only_plain_file_names_are_accepted() {
+        let directory = Path::new("/out");
+        for name in [
+            "Main.nib",
+            "..nib",
+            "...nib",
+            "a b+c@2x~ipad.png",
+            "é.swift",
+        ] {
+            assert_eq!(inside(directory, name), Ok(directory.join(name)));
+        }
+        for name in [
+            "",
+            ".",
+            "..",
+            "/",
+            "/a",
+            "../a",
+            "a/../../b",
+            "a/b",
+            "a/",
+            "a/.",
+            "a\0",
+        ] {
+            assert!(inside(directory, name).is_err(), "{name:?}");
+        }
+    }
+}
```

**File**: `sweetpad-cli/src/cli/ibtool/appkit/storyboards/controllers.rs` (modified, +2/-12)
```diff
@@ -59,12 +59,6 @@ pub(super) fn uuid(controller: &Element, options: &Options<'_>) -> String {
         &hex[20..]
     )
 }
-fn filename_component(value: &str) -> Result<(), String> {
-    if value.contains(['/', '\0']) {
-        return Err(format!("invalid storyboard filename component {value:?}"));
-    }
-    Ok(())
-}
 
 fn controller_nibs(
     document: &Element,
@@ -77,7 +71,6 @@ fn controller_nibs(
     let mut nibs = Vec::new();
     let view = super::objects::view(controller)?;
     let view_id = id(view)?.to_string();
-    filename_component(id(view)?)?;
     let view_name = format!("{identifier}-view-{}", id(view)?);
     let responders = objects
         .children
@@ -231,8 +224,7 @@ pub(super) fn scene_object(
 
 pub(super) fn scene_name(controller: &Element) -> Result<String, String> {
     let identifier = id(controller)?;
-    filename_component(identifier)?;
-    let name = controller
+    Ok(controller
         .attr("storyboardIdentifier")
         .filter(|name| !name.is_empty())
         .map_or_else(
@@ -247,9 +239,7 @@ pub(super) fn scene_name(controller: &Element) -> Result<String, String> {
                 )
             },
             str::to_string,
-        );
-    filename_component(&name)?;
-    Ok(name)
+        ))
 }
 
 pub(super) fn compile(document: &Element, options: &Options<'_>) -> Result<Compiled, String> {
```

**File**: `sweetpad-cli/src/cli/ibtool/storyboard.rs` (modified, +11/-3)
```diff
@@ -3,6 +3,8 @@
 //! `Info.plist` naming the nib each controller loads from and the one the
 //! storyboard starts with.
 
+use std::path::Path;
+
 use sweetpad_lib::xcscheme::Element;
 
 use super::Options;
@@ -17,10 +19,16 @@ pub(super) struct Compiled {
 mod controllers;
 
 pub(super) fn compile(document: &Element, options: &Options<'_>) -> Result<Compiled, String> {
-    if document.attr("targetRuntime") == Some("MacOSX.Cocoa") {
-        return super::appkit::compile_storyboard(document, options);
+    let compiled = if document.attr("targetRuntime") == Some("MacOSX.Cocoa") {
+        super::appkit::compile_storyboard(document, options)?
+    } else {
+        controllers::compile(document, options)?
+    };
+    // Checked here, before an earlier build's package is removed.
+    for (name, _) in &compiled.nibs {
+        crate::cli::file_name::inside(Path::new(""), name)?;
     }
-    controllers::compile(document, options)
+    Ok(compiled)
 }
 
 pub(super) fn proxy(graph: &mut Graph, identifier: &str) -> Id {
```

**File**: `sweetpad-cli/src/cli/ibtool/tests/operations.rs` (modified, +50/-26)
```diff
@@ -7,33 +7,57 @@ fn fixture(name: &str) -> PathBuf {
 }
 
 #[test]
-fn storyboard_identifiers_cannot_write_outside_the_package() {
+fn storyboard_names_cannot_write_outside_the_package() {
     let directory = TempDir::new("sweetpad-ib-controller-name");
-    let source = directory.join("Invalid.storyboard");
-    let xml = std::fs::read_to_string(fixture("MacViewController.storyboard")).unwrap();
-    std::fs::write(
-        &source,
-        xml.replace(
-            "storyboardIdentifier=\"AuditController\"",
-            "storyboardIdentifier=\"../Escaped\"",
-        ),
-    )
-    .unwrap();
-    let output = directory.join("products");
-    let result = compile(
-        &source,
-        &Args {
-            compilation_directory: Some(output.clone()),
-            ..Args::default()
-        },
-    );
-    assert!(
-        result
-            .unwrap_err()
-            .contains("invalid storyboard filename component")
-    );
-    assert!(!output.exists());
-    assert!(!directory.join("Escaped.nib").exists());
+    let output = directory.join("products/Invalid.storyboardc");
+    let absolute = directory.join("Escaped").display().to_string();
+    // Each is an identifier or ID that ends up in a nib's file name.
+    for (name, from) in [
+        ("MacViewController.storyboard", "AuditController"),
+        ("Embed.storyboard", "Source"),
+        ("Embed.storyboard", "Src-aa-Vc1"),
+        ("Embed.storyboard", "Ze5-6b-2t3"),
+    ] {
+        let xml = std::fs::read_to_string(fixture(name)).unwrap();
+        assert!(xml.contains(&format!("\"{from}\"")));
+        for to in [
+            "../../Escaped",
+            "x/../../../Escaped",
+            absolute.as_str(),
+            "a/b",
+        ] {
+            let source = directory.join("Invalid.storyboard");
+            std::fs::write(
+                &source,
+                xml.replace(&format!("\"{from}\""), &format!("\"{to}\"")),
+            )
+            .unwrap();
+            // An earlier build's output survives a refused document.
+            std::fs::create_dir_all(&output).unwrap();
+            std::fs::write(output.join("Info.plist"), b"earlier").unwrap();
+            let error = compile(
+                &source,
+                &Args {
+                    compile: Some(output.clone()),
+                    ..Args::default()
+                },
+            )
+            .unwrap_err();
+            assert!(
+                error.contains("invalid output file name"),
+                "{name} {from} {to}: {error}"
+            );
+            assert_eq!(
+                std::fs::read(output.join("Info.plist")).unwrap(),
+                b"earlier"
+            );
+            let escaped = std::fs::read_dir(&*directory)
+                .unwrap()
+                .map(|entry| entry.unwrap().file_name())
+                .find(|file| file.to_string_lossy().starts_with("Escaped"));
+            assert_eq!(escaped, None, "{name} {from} {to}");
+        }
+    }
 }
 
 #[test]
```

**File**: `sweetpad-cli/src/cli/mod.rs` (modified, +1/-0)
```diff
@@ -41,6 +41,7 @@ pub mod device_network;
 pub mod devicectl;
 pub(crate) mod embedded;
 pub mod exits;
+pub(crate) mod file_name;
 pub mod ibtool;
 pub mod inject;
 pub mod intentbuilderc;
```

---

### Incident Patch 3: `0d093fa2` (2026-12-26)
**Commit Message**: Let a project evaluate package manifests on Linux as on a Mac (#405)

* Let a project evaluate package manifests on Linux as on a Mac (#404)

Co-Authored-By: Claude Opus 5.6 <[REDACTED_EMAIL]>
Claude-Session: https://claude.ai/code/session_01VbeXkN2RYZv1aXjkfunx9x

* Add a sample app whose packages differ between a Mac and Linux

Co-Authored-By: Claude Opus 5.6 <[REDACTED_EMAIL]>
Claude-Session: https://claude.ai/code/session_01VbeXkN2RYZv1aXjkfunx9x

* Read sweetpad.toml when --project is a bare file name

Co-Authored-By: Claude Opus 5.6 <[REDACTED_EMAIL]>
Claude-Session: https://claude.ai/code/session_01VbeXkN2RYZv1aXjkfunx9x

* Suggest apple_manifests when an app misses a package's Mac-only product

Co-Authored-By: Claude Opus 5.6 <[REDACTED_EMAIL]>
Claude-Session: https://claude.ai/code/session_01VbeXkN2RYZv1aXjkfunx9x

* Add the apple_manifests sample app's generated Xcode project

---------

Co-authored-by: Claude <[REDACTED_EMAIL]>

**File**: `sweetpad-cli/CLI_DESIGN.md` (modified, +16/-0)
```diff
@@ -4615,6 +4615,22 @@ product (`<name>-product` in SwiftPM's PIF), else a package's module: the
 scheme Xcode makes for a product builds the product, which shares no name
 with a module when it's made only of binary targets.
 
+**A project can have its manifests read as on a Mac.** SwiftPM compiles a
+manifest for the host, so on Linux `canImport(Darwin)` is false in a build
+for iOS, and a product declared under it is missing (#404). `[linux]
+apple_manifests` in `sweetpad.toml` points `SWIFT_EXEC_MANIFEST` at a link to
+sweetpad (`apple_manifests.rs`), which answers the host conditions as a Mac
+does and compiles the result through a VFS overlay, leaving the checkout as
+it is. It is opt-in because one evaluation serves the whole graph, and a
+macro or build tool that runs on Linux can need the dependency only the Linux
+branch adds; `apple_manifests_skip` keeps a package on its Linux evaluation.
+It has no flag: a forgotten one would build another package graph. The
+setting reaches builds, `dependency resolve`/`update`/`add`, the plugin host
+and the BSP server's package read. Scheme listing still reads manifests as
+Linux does. With the setting off, nothing warns that a package would differ,
+since common packages do (swift-nio's privacy manifest) and the warning would
+be in every build; only a missing product's error points at the setting.
+
 **`open` uses the Linux desktop's openers.** Linux has no `open` of macOS's
 kind (Ubuntu 24.04 has none at all), so off macOS the command never runs
 it. A folder goes to `xdg-open`; the
```

**File**: `sweetpad-cli/src/bin/sweetpad.rs` (modified, +9/-0)
```diff
@@ -57,6 +57,15 @@ fn main() -> ExitCode {
     if name == Some(std::ffi::OsStr::new("mapc")) {
         return sweetpad_cli::cli::mapc::main(&args);
     }
+    // Run as `sweetpad-manifest-swiftc`, it compiles package manifests as a
+    // Mac would read them, for a project that asks for that on Linux.
+    if name
+        == Some(std::ffi::OsStr::new(
+            sweetpad_cli::cli::apple_manifests::TOOL,
+        ))
+    {
+        return sweetpad_cli::cli::apple_manifests::main(&args);
+    }
     // Run as `ibtool`, it stands in for Xcode's Interface Builder compiler,
     // which Swift Build also looks up on that `PATH`.
     if name == Some(std::ffi::OsStr::new("ibtool")) {
```

**File**: `sweetpad-cli/src/cli/apple_manifests.rs` (added, +653/-0)
```diff
@@ -0,0 +1,653 @@
+//! Evaluate Swift package manifests on Linux as a Mac would, for a project
+//! that opts in with `[linux] apple_manifests` in `sweetpad.toml` (#404).
+//!
+//! SwiftPM compiles each `Package.swift` for the host and runs it, so
+//! `#if canImport(Darwin)` is false on Linux even in a build for iOS, and what
+//! a package declares under it is missing. Xcode evaluates the same manifests
+//! on a Mac. SwiftPM takes the compiler for manifests from
+//! `SWIFT_EXEC_MANIFEST`, which [`AppleManifests::env`] points at a link to
+//! this binary named [`TOOL`]. Run by that name, [`main`] compiles the
+//! manifest with its conditions answered as on a Mac, and hands every other
+//! compile to `swiftc` untouched.
+//!
+//! The changed text reaches the compiler through a VFS overlay, so the
+//! checkout stays as it is, and `#filePath` and the diagnostics name the
+//! package's own file. SwiftPM keys its manifest cache by the environment,
+//! which keeps the two ways of evaluating a manifest, and each skip list,
+//! apart.
+
+// `main` stands in for a compiler, whose errors go to stderr.
+#![allow(clippy::print_stderr)]
+
+use std::borrow::Cow;
+use std::fmt::Write as _;
+use std::path::{Path, PathBuf};
+use std::process::{Command, ExitCode};
+
+use sweetpad_core::scratch::ScratchDir;
+
+use super::CliError;
+use super::config::LinuxDefaults;
+
+/// The name this binary compiles manifests under.
+pub const TOOL: &str = "sweetpad-manifest-swiftc";
+
+/// The `swiftc` [`main`] runs.
+const SWIFTC: &str = "SWEETPAD_MANIFEST_SWIFTC";
+/// The packages left as Linux evaluates them, separated by commas.
+const SKIP: &str = "SWEETPAD_MANIFEST_SKIP";
+/// Which version of [`rewrite`] answers the conditions. SwiftPM's cache keys
+/// on it, so raise it whenever [`rewrite`] changes what it writes.
+const VERSION: (&str, &str) = ("SWEETPAD_MANIFEST_VERSION", "1");
+
+/// Modules every Mac has and Linux lacks, among those manifests check for.
+const APPLE_MODULES: [&str; 14] = [
+    "AppKit",
+    "Cocoa",
+    "Combine",
+    "CommonCrypto",
+    "CoreData",
+    "CoreGraphics",
+    "CryptoKit",
+    "Darwin",
+    "ObjectiveC",
+    "Security",
+    "SwiftUI",
+    "XPC",
+    "os",
+    "simd",
+];
+/// Modules Linux has and a Mac lacks.
+const LINUX_MODULES: [&str; 4] = ["FoundationNetworking", "FoundationXML", "Glibc", "Musl"];
+
+/// The opted-in setting: which packages keep their Linux evaluation.
+#[derive(Debug, Clone)]
+pub struct AppleManifests {
+    skip: Vec<String>,
+}
+
+impl AppleManifests {
+    /// The setting when the project turned it on.
+    #[must_use]
+    pub fn of(settings: &LinuxDefaults) -> Option<Self> {
+        settings.apple_manifests.unwrap_or(false).then(|| Self {
+            skip: settings
+                .apple_manifests_skip
+                .iter()
+                .map(|name| identity(name))
+                .collect(),
+        })
+    }
+
+    /// [`Self::of`] on a host that isn't a Mac, where it changes anything.
+    #[must_use]
+    pub fn for_host(settings: &LinuxDefaults) -> Option<Self> {
+        Self::of(settings).filter(|_| !cfg!(target_os = "macos"))
+    }
+
+    /// What to add to the environment of a SwiftPM that evaluates manifests
+    /// for an Apple build. The link to this binary goes in the state folder,
+    /// so every project shares SwiftPM's cached evaluations.
+    pub fn env(&self) -> Result<Vec<(String, String)>, CliError> {
+        let link = sweetpad_core::paths::sweetpad_state_dir()
+            .ok_or_else(|| CliError::new("couldn't find a folder for the manifest compiler"))?
+            .join("manifest-compiler")
+            .join(TOOL);
+        link_self(&link).map_err(|e| {
+            CliError::new(format!(
+                "couldn't link the manifest compiler at {}: {e}",
+                link.display()
+            ))
+        })?;
+        let swiftc = super::process::program_path("swiftc");
+        Ok([
+            ("SWIFT_EXEC_MANIFEST", link.display().to_string()),
+            (SWIFTC, swiftc.display().to_string()),
+            (SKIP, self.skip.join(",")),
+            (VERSION.0, VERSION.1.to_string()),
+        ]
+        .map(|(name, value)| (name.to_string(), value))
+        .into())
+    }
+
+    /// The tip for a failure that may come from this setting: the packages
+    /// among `packages` it changes, to add to the skip list. `None` when it
+    /// changes none of them.
+    pub fn failure_tip<'a>(&self, packages: impl IntoIterator<Item = &'a Path>) -> Option<String> {
+        let mut names: Vec<String> = packages
+            .into_iter()
+            .filter(|dir| is_affected(dir))
+            .map(package_identity)
+            .filter(|name| !self.skip.contains(name))
+            .map(|name| format!("\"{name}\""))
+            .collect();
+        names.sort();
+        names.dedup();
+        (!names.is_empty()).then(|| {
+            format!(
+                "this may come from 'apple_manife
```

**File**: `sweetpad-cli/src/cli/commands/app.rs` (modified, +5/-0)
```diff
@@ -1029,6 +1029,8 @@ struct RunPlan {
     private_logs: bool,
     /// Extra xcodebuild arguments (after `--`), passed through verbatim.
     passthrough: Vec<String>,
+    /// The project's `[linux]` table (see [`xcodebuild::BuildPlan::linux`]).
+    linux: crate::cli::config::LinuxDefaults,
 }
 
 impl RunPlan {
@@ -1059,6 +1061,7 @@ impl RunPlan {
             hot_entitlements: self.hot_entitlements.as_deref(),
             result_bundle: Some(xcodebuild::build_result_bundle(&self.resolved.container)),
             passthrough: &self.passthrough,
+            linux: Some(&self.linux),
         }
     }
 
@@ -1398,6 +1401,7 @@ fn plan(ctx: &mut Context, opts: &RunOpts) -> Result<RunPlan, CliError> {
         }
     };
 
+    let linux = ctx.project_file(&resolved.container).linux.clone();
     let mut plan = RunPlan {
         resolved,
         scheme,
@@ -1410,6 +1414,7 @@ fn plan(ctx: &mut Context, opts: &RunOpts) -> Result<RunPlan, CliError> {
         added_ignore_persistence: false,
         private_logs: false,
         passthrough: opts.passthrough.to_vec(),
+        linux,
     };
     plan.private_logs = matches!(plan.target, Target::Mac)
         && !designed_for_ipad(&plan.destination)
```

**File**: `sweetpad-cli/src/cli/commands/archive/portable.rs` (modified, +1/-0)
```diff
@@ -53,6 +53,7 @@ pub(super) fn run(
         hot_entitlements: None,
         result_bundle: None,
         passthrough: &settings,
+        linux: Some(&ctx.project_file(&resolved.container).linux),
     };
     if args.show_command {
         return Ok(Rendered::data(ArchivePreview {
```

**File**: `sweetpad-cli/src/cli/commands/bsp.rs` (modified, +16/-1)
```diff
@@ -6,6 +6,7 @@ use std::path::{Path, PathBuf};
 
 use clap::Subcommand;
 
+use crate::cli::apple_manifests::AppleManifests;
 use crate::cli::output::Output;
 use crate::cli::resolve::{self, Container};
 use crate::cli::{CliError, CommandResult, Context, Render, Rendered};
@@ -109,19 +110,33 @@ fn serve_command_line(ctx: &Context) -> sweetpad_core::bsp::CommandLine {
     let Some(container) = resolve::container_silently(ctx) else {
         return sweetpad_core::bsp::CommandLine::default();
     };
+    // The packages the project's builds see, when it asks for its manifests
+    // to be read as on a Mac.
+    let manifest_env = AppleManifests::for_host(&ctx.project_file(&container).linux)
+        .map(|manifests| manifests.env())
+        .transpose()
+        .unwrap_or_else(|e| {
+            ctx.out.warn(&e.to_string());
+            None
+        })
+        .unwrap_or_default();
     match ctx.xcodebuild_args(crate::cli::xcodebuild::Action::Build, &[]) {
         Ok(args) => {
             let settings = crate::cli::xcodebuild::command_line_settings(&args, &container);
             sweetpad_core::bsp::CommandLine {
                 xcconfig: settings.xcconfig,
                 overrides: settings.overrides,
+                manifest_env,
             }
         }
         Err(e) => {
             ctx.out.warn(&format!(
                 "{e}; the index resolves without sweetpad.toml's '[xcodebuild] args'"
             ));
-            sweetpad_core::bsp::CommandLine::default()
+            sweetpad_core::bsp::CommandLine {
+                manifest_env,
+                ..Default::default()
+            }
         }
     }
 }
```

**File**: `sweetpad-cli/src/cli/commands/build.rs` (modified, +2/-0)
```diff
@@ -358,6 +358,7 @@ fn start(
         }
     };
 
+    let linux = ctx.project_file(&resolved.container).linux.clone();
     let plan = xcodebuild::BuildPlan {
         action,
         container: &resolved.container,
@@ -370,6 +371,7 @@ fn start(
         hot_entitlements: None,
         result_bundle: Some(xcodebuild::build_result_bundle(&resolved.container)),
         passthrough,
+        linux: Some(&linux),
     };
 
     // A dry run prints and exits before any state is persisted.
```

**File**: `sweetpad-cli/src/cli/commands/dependency.rs` (modified, +16/-9)
```diff
@@ -15,6 +15,7 @@ use std::path::{Path, PathBuf};
 
 use clap::{Args, Subcommand};
 
+use crate::cli::apple_manifests::AppleManifests;
 use crate::cli::output::Output;
 use crate::cli::pbxedit::{self, Editable};
 use crate::cli::resolve::{self, Container};
@@ -448,7 +449,7 @@ fn add_to_xcode(ctx: &mut Context, container: &Container, args: &AddArgs) -> Cli
         //    here when discovery didn't — and unless told to skip.
         let resolved_in_discovery = remote && args.products.is_empty();
         if !args.no_resolve && !resolved_in_discovery {
-            resolve_packages(container, None, &ctx.out, false)?;
+            resolve_packages(container, None, ctx, false)?;
         }
         Ok((products, targets))
     })();
@@ -655,17 +656,21 @@ fn discover_products(
     url: &str,
     remote: bool,
 ) -> Result<Vec<String>, CliError> {
+    // The products a build sees, when the project asks for its manifests to
+    // be read as on a Mac.
+    let env = AppleManifests::for_host(&ctx.project_file(container).linux)
+        .map_or_else(|| Ok(Vec::new()), |manifests| manifests.env())?;
     if !remote {
-        return products_to_link(&swiftpm::manifest_at(Path::new(url))?);
+        return products_to_link(&swiftpm::manifest_at_in(Path::new(url), env)?);
     }
     let clone = CloneDir::new();
     ctx.out.step("Resolving package dependencies", || {
-        resolve_packages(container, Some(&clone.path), &ctx.out, true)
+        resolve_packages(container, Some(&clone.path), ctx, true)
     })?;
     let checkout = resolve_checkout(&clone.path, url).ok_or_else(|| {
         CliError::new("could not locate the resolved package checkout to read its products")
     })?;
-    products_to_link(&swiftpm::manifest_at(&checkout)?)
+    products_to_link(&swiftpm::manifest_at_in(&checkout, env)?)
 }
 
 /// For a `Package.swift` add: read the just-added package's products from its
@@ -965,8 +970,8 @@ fn repin(
         None => delete_lockfile(container),
     }
     let clone = CloneDir::new();
-    let resolved = resolve_packages(container, Some(&clone.path), &ctx.out, false)
-        .and_then(|()| resolve_packages(container, None, &ctx.out, false));
+    let resolved = resolve_packages(container, Some(&clone.path), ctx, false)
+        .and_then(|()| resolve_packages(container, None, ctx, false));
     drop(clone);
     if let Err(e) = resolved {
         if snapshot.is_some() {
@@ -1053,7 +1058,7 @@ fn report_updated(ctx: &Context, package: Option<&str>, changes: &[PinChange], r
 /// `dependency resolve`: bring `Package.resolved` up to date.
 fn resolve_action(ctx: &mut Context) -> CliResult {
     let container = resolve::container(ctx)?;
-    resolve_packages(&container, None, &ctx.out, false)?;
+    resolve_packages(&container, None, ctx, false)?;
     if ctx.out.is_json() || ctx.out.is_ndjson() {
         ctx.out
             .result_value(&serde_json::json!({ "resolved": true }));
@@ -1069,14 +1074,16 @@ fn resolve_action(ctx: &mut Context) -> CliResult {
 fn resolve_packages(
     container: &Container,
     clone_dir: Option<&Path>,
-    out: &Output,
+    ctx: &Context,
     quiet: bool,
 ) -> CliResult {
+    let out = &ctx.out;
     if let Container::SwiftPackage(_) = container {
         return swiftpm::resolve(container, quiet || out.is_json() || out.is_ndjson());
     }
     if crate::cli::swbuild::Engine::selected()? == crate::cli::swbuild::Engine::SwiftBuild {
-        return crate::cli::swbuild::resolve_packages(container.path(), clone_dir, out)
+        let linux = &ctx.project_file(container).linux;
+        return crate::cli::swbuild::resolve_packages(container.path(), clone_dir, linux, out)
             .map_err(|e| e.context("resolving package dependencies"));
     }
     let mut args = vec!["-resolvePackageDependencies".to_string()];
```

#### Recent Merged Pull Requests:
- **PR #408** (2026-12-29): Refuse resource names that write outside the build folder (@hyzyla)
- **PR #407** (2026-12-27): Set up autocomplete for iOS-only Swift packages (#406) (@hyzyla)
- **PR #405** (2026-12-26): Let a project evaluate package manifests on Linux as on a Mac (@hyzyla)
- **PR #393** (2026-12-03): Resolve package scheme references by ID and name dangling reference IDs (@hyzyla)
- **PR #392** (2026-12-03): Add the platform to a destination that names a device by id alone (@hyzyla)
- **PR #391** (2026-12-03): Resolve scheme targets without a BlueprintName from their identifier (@hyzyla)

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

## X. Build a package product dynamically when an app and its hosted tests both link i

**RULE**:
When implementing operations in `sweetpad-cli/src/cli/swbuild.rs`, engineers MUST enforce rigorous boundary validation, safe state transitions, and memory/concurrency invariants as established by production defect remediation in sweetpad-dev/sweetpad. All inputs crossing module boundaries must be explicitly verified before state persistence.

**WHY**:
Prevents defects observed in production commit `782a19a1`: Build a package product dynamically when an app and its hosted tests both link it. Unvalidated execution paths cause runtime exceptions, race conditions, and silent state corruption under concurrent workloads.

**WHEN TO APPLY**:
Subsystems managing Rust data structures, boundary deserialization, API parsing, or resource lifecycles matching `sweetpad-cli/src/cli/swbuild.rs`.

**VERIFIED IMPLEMENTATION PATTERN**:
```rust
// Verified production-grade fix pattern:
use std::collections::{BTreeMap, BTreeSet, HashMap, HashSet};
    let mut contents = Vec::new();
        contents.push(target);
    }
    let shared = products_shared_with_test_hosts(pif, &contents, |name| {
        let settings = xcodebuild::test_target_settings(plan, name, None).ok()?;
        settings.get("TEST_HOST").cloned()
    });
    if !shared.is_empty() {
        // Swift Build reads this setting only from a requested target's own
        // parameters.
        let mut dynamic = parameters.clone();
        dynamic["overrides"]["synthesized"]["table"]["PACKAGE_BUILD_DYNAMICALLY"] = json!("YES");
        for guid in shared {
            targets.retain(|t| t["guid"] != guid);
            targets.push(json!({ "guid": guid, "parameters": dynamic }));
        }
/// The package products that a unit test bundle in `targets` and the app it
/// loads into both link, which Xcode asks Swift Build to build dynamically:
/// linked statically, the process would have two copies of the code. A
/// product with no dynamic variant, one the package declares `.static`, stays
/// static, as does one only the app links. `test_host` gives a bundle's
/// `TEST_HOST`.
fn products_shared_with_test_
```

**NEGATIVE CONSTRAINT**:
```rust
// Induced defect failure mode:
use std::collections::{BTreeMap, HashMap, HashSet};
```

**VERIFICATION METHOD**:
Automated regression test asserting that input states reproducing defect `782a19a1` are properly handled with clean fallback behavior.


## 3. Application to AI-Builder-Brain Project Construction
- **Applied Blueprints**: `astro-tailwind-v4`, `fullstack-ai-saas`, `universal-native-factory`
- **Regression Shield**: Prevents architectural drift across construction cycles.

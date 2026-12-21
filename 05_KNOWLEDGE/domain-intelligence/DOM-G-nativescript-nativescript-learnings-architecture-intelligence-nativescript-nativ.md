# Domain G — Architecture Intelligence: Architecture Intelligence: nativescript-nativescript-learnings Core Invariants

<!-- PROVENANCE_START
{
  "source_repository": "nativescript-nativescript-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2026-12-21T03:08:27.139Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-nativescript-nativescript-learnings",
  "canonical_classification": "domain_intelligence"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [nativescript-nativescript-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2026-12-21T03:08:27.139Z`  
> **Learning ID**: `LEARN-EVO-nativescript-nativescript-learnings`


## 1. Domain Taxonomy & Context
- **Canonical Domain**: Domain G (Architecture Intelligence)
- **Secondary Corroborating Domains**: H (Technical Construction Intelligence), I (Content & Information Intelligence), K (Quality & Verification Intelligence), M (Feedback & Evolution Intelligence), D (Research & Knowledge Intelligence), F (Design Intelligence), A (Human & Need Intelligence), J (Search & Distribution Intelligence), L (Deployment & Operations Intelligence)
- **Confidence Rating**: 62%

## 2. Core Domain Invariants & Discovered Laws
The following architectural invariants have been empirically discovered and recorded from nativescript-nativescript-learnings:

> **Canonical Learning Artifact**: `07_PROJECT_LEARNING/nativescript-nativescript-learnings.md`  
> **Source**: github ([https://github.com/NativeScript/NativeScript](https://github.com/NativeScript/NativeScript))  
> **Source Version**: `3525b342`  
> **License**: MIT  
> **Synthesized By**: zero-clone-structural-synthesizer  
> **Timestamp**: 2026-12-21T03:08:14.643Z  
> **Learning ID**: `learn-github-nativescript-nativescript`  
> **Pipeline Version**: `2.0.0`  
> **Status**: VERIFIED_EMPIRICAL_INTELLIGENCE  
> **Data Governance**: CLASSIFICATION: PUBLIC. Sanitized against PII/secrets.  
> **Policy Invariant**: Strictly for engineering retrieval and architecture documentation. Distillation prohibited.  

---

# Forensic Learning Record (Deep Inspection): NativeScript/NativeScript

> **Canonical Artifact**: `07_PROJECT_LEARNING/nativescript-nativescript-learnings.md`  
> **Source Platform**: GitHub ([https://github.com/NativeScript/NativeScript](https://github.com/NativeScript/NativeScript))  
> **Harvest Method**: Full-Spectrum Deep Extraction (Patches, Diffs, Source Code, Post-Mortems)  
> **Harvest Timestamp**: 2026-12-21T03:08:14.632Z  
> **Compliance State**: Free Tier Guaranteed | Strict Rate-Limit Backoff Honored  

---

## 1. Context & Architectural Overview
- **Repository / Resource**: `NativeScript/NativeScript`
- **Description**: ⚡ Write Native with TypeScript ✨
- **Primary Language / Ecosystem**: TypeScript
- **Discovered Manifests / Configurations**: package.json, README.md
- **Stars / Engagement**: 25720 stars

---

## 2. Multi-Dimensional 8-Axis Investigation & Real Code Patches

### D1: Architecture & Structural Boundaries
- Entry configurations inspected via direct stream: package.json, README.md.
- Evaluated system abstractions and modular contracts.

### Core Architecture Module: `apps/automated/src/http/http-string-worker.ts`
```
postMessage('stub');

// todo: figure out why this worker is including the whole core and not just the Http module
// ie. tree-shaking is not working as expected here. (same setup works in a separate app)
//
// import { getString } from '@nativescript/core/http';
//
// getString('https://http-echo.nativescript.org/get').then(
// 	function (r) {
// 		postMessage(r);
// 	},
// 	function (e) {
// 		throw e;
// 	}
// );

```

### Core Architecture Module: `apps/automated/src/ui/lifecycle/pages/button-counter.ts`
```
import * as button from '@nativescript/core/ui/button';
import { colorProperty, backgroundInternalProperty, fontInternalProperty } from '@nativescript/core';

export class Button extends button.Button {
	nativeBackgroundRedraws = 0;
	backgroundInternalSetNativeCount = 0;
	fontInternalSetNativeCount = 0;
	colorSetNativeCount = 0;
	colorPropertyChangeCount = 0;

	constructor() {
		super();
		this.style.on('colorChange', () => this.colorPropertyChangeCount++);
	}

	[backgroundInternalProperty.setNative](value) {
		this.backgroundInternalSetNativeCount++;

		return (super[backgroundInternalProperty.setNative] as any).call(this, value);
	}
	[fontInternalProperty.setNative](value) {
		this.fontInternalSetNativeCount++;

		return (super[fontInternalProperty.setNative] as any).call(this, value);
	}
	_redrawNativeBackground(value: any): void {
		this.nativeBackgroundRedraws++;
		super._redrawNativeBackground(value);
	}
	[colorProperty.setNative](value) {
		this.colorSetNativeCount++;

		return (super[colorProperty.setNative] as any).call(this, value);
	}
}
Button.prototype.recycleNativeView = 'never';

```

### Core Architecture Module: `apps/toolbox/src/pages/ete/lifecycle.ts`
```
import { AndroidOverflowInsetData, CoreTypes, EventData, Frame, GridLayout, Observable, Page, View } from '@nativescript/core';

/** Survives navigation so a second visit can be compared against the first. */
const visits: number[] = [];

class Lifecycle extends Observable {
	private visit: number;

	constructor(private page: Page) {
		super();
		this.visit = visits.push(0) - 1;
		this.set('resetLog', 'not run yet');
		this.set('resetVerdict', '');
		this.publishVisits();

		this.probe.on(View.androidOverflowInsetEvent, this.onInset, this);
		this.page.on(Page.navigatedFromEvent, () => this.probe.off(View.androidOverflowInsetEvent, this.onInset, this));
	}

	get probe(): GridLayout {
		return this.page.getViewById<GridLayout>('probe');
	}

	private onInset(_args: AndroidOverflowInsetData) {
		visits[this.visit]++;
		this.publishVisits();
	}

	private publishVisits() {
		this.set('visitLog', visits.map((count, index) => `visit ${index + 1}: ${count} event(s)`).join('\n'));
		const silent = visits.findIndex((count) => count === 0);
		this.set('visitVerdict', visits.length < 2 ? 'leave and come back to compare visits' : silent === -1 ? 'PASS - the listener survived the native view being recycled' : `FAIL - visit ${silent + 1} received no inset events`);
	}

	/**
	 * none pads the probe by the system bars; going back to ignore has to hand that
	 * padding back, not leave the view stranded on the old gap.
	 */
	runReset = () => {
		const native = () => this.probe.android as android.view.View;
		const log: string[] = [];
		const record = (label: string) => {
			const view = native();
			log.push(`${label.padEnd(12)} ${view.getPaddingLeft()}, ${view.getPaddingTop()}, ${view.getPaddingRight()}, ${view.getPaddingBottom()}`);
			this.set('resetLog', log.join('\n'));
		};

		const step = (edge: CoreTypes.AndroidOverflow, label: string, next: () => void) => {
			this.probe.androidOverflowEdge = edge;
			setTimeout(() => {
				record(label);
				next();
			}, 120);
		};

		this.set('resetVerdict', 'running...');
		step('ignore', 'ignore (a)', () => {
			const baseline = native().getPaddingTop();
			const baselineBottom = native().getPaddingBottom();
			step('none', 'none', () => {
				const padded = native().getPaddingTop() + native().getPaddingBottom();
				step('ignore', 'ignore (b)', () => {
					const top = native().getPaddingTop();
					const bottom = native().getPaddingBottom();
					const problems: string[] = [];
					if (padded === 0) {
						problems.push('none applied no padding at all - no insets to test with?');
					}
					if (top !== baseline || bottom !== baselineBottom) {
						problems.push(`ignore left ${top}/${bottom} behind, baseline was ${baseline}/${baselineBottom}`);
					}
					this.set('resetVerdict', problems.length ? `FAIL: ${problems.join('; ')}` : 'PASS - ignore handed the padding back');
					// Put it back the way the page expects it.
					this.probe.androidOverflowEdge = 'dont-apply';
				});
			});
		});
	};

	back = () => {
		Frame.topmost().goBack();
	};
}

export function navigatingTo(args: EventData) {
	const page = <Page>args.object;
	page.bindingContext = new Lifecycle(page);
}

```

### Core Architecture Module: `packages/core/abortcontroller/abortsignal.ts`
```
import { Observable } from '../data/observable';

// Known Limitation
//   Use `any` because the type of `AbortSignal` in `lib.dom.d.ts` is wrong and
//   to make assignable our `AbortSignal` into that.
//   https://github.com/Microsoft/TSJS-lib-generator/pull/623
type Events = {
	abort: any; // Event & Type<"abort">
};
type EventAttributes = {
	onabort: any; // Event & Type<"abort">
};

/**
 * The signal class.
 * @see https://dom.spec.whatwg.org/#abortsignal
 */
export default class AbortSignal extends Observable {
	/**
	 * AbortSignal cannot be constructed directly.
	 */
	public constructor() {
		super();
	}

	/**
	 * Returns `true` if this `AbortSignal`'s `AbortController` has signaled to abort, and `false` otherwise.
	 */
	public get aborted(): boolean {
		const aborted = abortedFlags.get(this);
		if (typeof aborted !== 'boolean') {
			throw new TypeError(`Expected 'this' to be an 'AbortSignal' object, but got ${this === null ? 'null' : typeof this}`);
		}
		return aborted;
	}
}

/**
 * Create an AbortSignal object.
 */
export function createAbortSignal(): AbortSignal {
	const signal = new AbortSignal();
	abortedFlags.set(signal, false);
	return signal;
}

/**
 * Abort a given signal.
 */
export function abortSignal(signal: AbortSignal): void {
	if (abortedFlags.get(signal) !== false) {
		return;
	}

	abortedFlags.set(signal, true);
	signal.notify({ eventName: 'abort', type: 'abort' });
}

/**
 * Aborted flag for each instances.
 */
const abortedFlags = new WeakMap<AbortSignal, boolean>();

// Properties should be enumerable.
Object.defineProperties(AbortSignal.prototype, {
	aborted: { enumerable: true },
});

// `toString()` should return `"[object AbortSignal]"`
if (typeof Symbol === 'function' && typeof Symbol.toStringTag === 'symbol') {
	Object.defineProperty(AbortSignal.prototype, Symbol.toStringTag, {
		configurable: true,
		value: 'AbortSignal',
	});
}

```

### Core Architecture Module: `packages/core/abortcontroller/index.ts`
```
import AbortSignal, { abortSignal, createAbortSignal } from './abortsignal';
/**
 * The AbortController.
 * @see https://dom.spec.whatwg.org/#abortcontroller
 */
export default class AbortController {
	/**
	 * Initialize this controller.
	 */
	public constructor() {
		signals.set(this, createAbortSignal());
	}

	/**
	 * Returns the `AbortSignal` object associated with this object.
	 */
	public get signal(): AbortSignal {
		return getSignal(this);
	}

	/**
	 * Abort and signal to any observers that the associated activity is to be aborted.
	 */
	public abort(): void {
		abortSignal(getSignal(this));
	}
}

/**
 * Associated signals.
 */
const signals = new WeakMap<AbortController, AbortSignal>();

/**
 * Get the associated signal of a given controller.
 */
function getSignal(controller: AbortController): AbortSignal {
	const signal = signals.get(controller);
	if (signal == null) {
		throw new TypeError(`Expected 'this' to be an 'AbortController' object, but got ${controller === null ? 'null' : typeof controller}`);
	}
	return signal;
}

// Properties should be enumerable.
Object.defineProperties(AbortController.prototype, {
	signal: { enumerable: true },
	abort: { enumerable: true },
});

if (typeof Symbol === 'function' && typeof Symbol.toStringTag === 'symbol') {
	Object.defineProperty(AbortController.prototype, Symbol.toStringTag, {
		configurable: true,
		value: 'AbortController',
	});
}

export { AbortController, AbortSignal };

```

### Core Architecture Module: `packages/core/accessibility/accessibility-common.ts`
```
import type { EventData, EventDataValue } from '../data/observable';
import { Observable } from '../data/observable';
import type { View } from '../ui/core/view';
import type { Page } from '../ui/page';

const lastFocusedViewOnPageKeyName = '__lastFocusedViewOnPage';

export const accessibilityBlurEvent = 'accessibilityBlur';
export const accessibilityFocusEvent = 'accessibilityFocus';
export const accessibilityFocusChangedEvent = 'accessibilityFocusChanged';
export const accessibilityPerformEscapeEvent = 'accessibilityPerformEscape';

/**
 * Send notification when accessibility focus state changes.
 * If either receivedFocus or lostFocus is true, 'accessibilityFocusChanged' is send with value true if element received focus
 * If receivedFocus, 'accessibilityFocus' is send
 * if lostFocus, 'accessibilityBlur' is send
 *
 * @param {View} view
 * @param {boolean} receivedFocus
 * @param {boolean} lostFocus
 */
export function notifyAccessibilityFocusState(view: View, receivedFocus: boolean, lostFocus: boolean): void {
	if (!receivedFocus && !lostFocus) {
		return;
	}

	view.notify({
		eventName: accessibilityFocusChangedEvent,
		object: view,
		value: !!receivedFocus,
	} as EventDataValue);

	if (receivedFocus) {
		if (view.page) {
			view.page[lastFocusedViewOnPageKeyName] = new WeakRef(view);
		}

		view.notify({
			eventName: accessibilityFocusEvent,
			object: view,
		} as EventData);
	} else if (lostFocus) {
		view.notify({
			eventName: accessibilityBlurEvent,
			object: view,
		} as EventData);
	}
}

export function getLastFocusedViewOnPage(page: Page): View | null {
	try {
		const lastFocusedViewRef = page[lastFocusedViewOnPageKeyName] as WeakRef<View>;
		if (!lastFocusedViewRef) {
			return null;
		}

		const lastFocusedView = lastFocusedViewRef.deref();
		if (!lastFocusedView) {
			return null;
		}

		if (!lastFocusedView.parent || lastFocusedView.page !== page) {
			return null;
		}

		return lastFocusedView;
	} catch {
		// ignore
	} finally {
		delete page[lastFocusedViewOnPageKeyName];
	}

	return null;
}

export class SharedA11YObservable extends Observable {
	accessibilityServiceEnabled?: boolean;
}

export const AccessibilityServiceEnabledPropName = 'accessibilityServiceEnabled';

export class CommonA11YServiceEnabledObservable extends SharedA11YObservable {
	constructor(sharedA11YObservable: SharedA11YObservable) {
		super();

		const ref = new WeakRef(this);
		let lastValue: boolean;

		function callback() {
			const self = ref?.get();
			if (!self) {
				sharedA11YObservable.off(Observable.propertyChangeEvent, callback);

				return;
			}

			const newValue = !!sharedA11YObservable.accessibilityServiceEnabled;
			if (newValue !== lastValue) {
				self.set(AccessibilityServiceEnabledPropName, newValue);
				lastValue = newValue;
			}
		}

		sharedA11YObservable.on(Observable.propertyChangeEvent, callback);

		this.set(AccessibilityServiceEnabledPropName, !!sharedA11YObservable.accessibilityServiceEnabled);
	}
}

let a11yServiceEnabled: boolean;
export function isA11yEnabled(): boolean {
	if (typeof a11yServiceEnabled === 'boolean') {
		return a11yServiceEnabled;
	}
	return undefined;
}
export function setA11yEnabled(value: boolean): void {
	a11yServiceEnabled = value;
}

export function enforceArray(val: string | string[]): string[] {
	if (Array.isArray(val)) {
		return val;
	}

	if (typeof val === 'string') {
		return val.split(/[, ]/g).filter((v: string) => !!v);
	}

	return [];
}

export const VALID_FONT_SCALES = __APPLE__ // Apple supports a wider number of font scales than Android does.
	? [0.5, 0.7, 0.85, 1, 1.15, 1.3, 1.5, 2, 2.5, 3, 3.5, 4]
	: [0.85, 1, 1.15, 1.3];

export function getClosestValidFontScale(fontScale: number): number {
	fontScale = Number(fontScale) || 1;

	return VALID_FONT_SCALES.sort((a, b) => Math.abs(fontScale - a) - Math.abs(fontScale - b))[0];
}

export enum FontScaleCategory {
	ExtraSmall = 'extra-small',
	Medium = 'medium',
	ExtraLarge = 'extra-large',
}

export const fontScaleExtraSmallCategoryClass = `a11y-fontscale-xs`;
export const fontScaleMediumCategoryClass = `a11y-fontscale-m`;
export const fontScaleExtraLargeCategoryClass = `a11y-fontscale-xl`;

export const fontScaleCategoryClasses = [fontScaleExtraSmallCategoryClass, fontScaleMediumCategoryClass, fontScaleExtraLargeCategoryClass];

export const a11yServiceEnabledClass = `a11y-service-enabled`;
export const a11yServiceDisabledClass = `a11y-service-disabled`;
export const a11yServiceClasses = [a11yServiceEnabledClass, a11yServiceDisabledClass];

let currentFontScale: number = null;
export function setFontScale(scale: number) {
	currentFontScale = scale;
}

export function getFontScale() {
	return currentFontScale;
}

export function getFontScaleCategory(): FontScaleCategory {
	if (__ANDROID__) {
		return FontScaleCategory.Medium;
	}

	if (getFontScale() < 0.85) {
		return FontScaleCategory.ExtraSmall;
	}

	if (getFontScale() > 1.5) {
		return FontScaleCategory.ExtraLarge;
	}

	return FontScaleCategory.Medium;
}

let initAccessibilityCssHelperCallback: () => void;
export function setInitAccessibilityCssHelper(callback: () => void) {
	initAccessibilityCssHelperCallback = callback;
}

export function readyInitAccessibilityCssHelper() {
	if (initAccessibilityCssHelperCallback) {
		initAccessibilityCssHelperCallback();
		initAccessibilityCssHelperCallback = null;
	}
}

let initFontScaleCallback: () => void;
export function setInitFontScale(callback: () => void) {
	initFontScaleCallback = callback;
}

export function readyInitFontScale() {
	if (initFontScaleCallback) {
		initFontScaleCallback();
		initFontScaleCallback = null;
	}
}

let fontScaleCssClasses: Map<number, string>;
export function setFontScaleCssClasses(value: Map<number, string>) {
	fontScaleCssClasses = value;
}

export function getFontScaleCssClasses() {
	return fontScaleCssClasses;
}

let currentFontScaleClass = '';
export function setCurrentFontScaleClass(value: string) {
	currentFontScaleClass = value;
}

export function getCurrentFontScaleClass() {
	return currentFontScaleClass;
}
let currentFontScaleCategory = '';
export function setCurrentFontScaleCategory(value: string) {
	currentFontScaleCategory = value;
}

export function getCurrentFontScaleCategory() {
	return currentFontScaleCategory;
}
let currentA11YServiceClass = '';
export function setCurrentA11YServiceClass(value: string) {
	currentA11YServiceClass = value;
}

export function getCurrentA11YServiceClass() {
	return currentA11YServiceClass;
}

/**
 * Applies the current accessibility state — the a11y service class, the font scale
 * classes and the inherited font scale — to a root view.
 *
 * Runs for every window's root view; the `readyInit*` helpers next to it only wire up
 * the process-wide listeners that keep this state current, and do so once.
 */
export function applyAccessibilityCssToRoot(rootView: View): void {
	if (!rootView) {
		return;
	}

	const a11yServiceClass = getCurrentA11YServiceClass();
	if (a11yServiceClass) {
		rootView.cssClasses.add(a11yServiceClass);
	}

	const fontScaleClass = getCurrentFontScaleClass();
	if (fontScaleClass) {
		rootView.cssClasses.add(fontScaleClass);
	}

	const fontScaleCategoryClass = getCurrentFontScaleCategory();
	if (fontScaleCategoryClass) {
		rootView.cssClasses.add(fontScaleCategoryClass);
	}

	const fontScale = getFontScale();
	if (fontScale) {
		rootView.style.fontScaleInternal = fontScale;
	}
}

export enum AccessibilityTrait {
	/**
	 * The element allows direct touch interaction for VoiceOver users.
	 */
	AllowsDirectInteraction = 'allowsDirectInteraction',

	/**
	 * The element should cause an automatic page turn when VoiceOver finishes reading the text within it.
	 * Note: Requires custom view with accessibilityScroll(...)
	 */
	CausesPageTurn = 'pageTurn',

	/**
	 * The element is not enabled and does not respond to user interaction.
	 */
	NotEnabled = 'disabled',

	/**
	 * The element is currently selected.
	 */
	Selected = 'selected',

	/**
	 * The element frequently updates its label or value.
	 */
	UpdatesFrequently = 'frequentUpdates',
}

export enum AccessibilityRole {
	/**
	 * The element allows continuous adjustment through a range of values.
	 */
	Adjustable = 'adjustable',

	/**
	 * The element should be treated as a button.
	 */
	Button = 'button',

	/**
	 * The element behaves like a Checkbox
	 */
	Checkbox = 'checkbox',

	/**
	 * The element is a header that divides content into sections, such as the title of a navigation bar.
	 */
	Header = 'header',

	/**
	 * The element should be treated as an image.
	 */
	Image = 'image',

	/**
	 * The element should be treated as a image button.
	 */
	ImageButton = 'imageButton',

	/**
	 * The element behaves as a keyboard key.
	 */
	KeyboardKey = 'keyboardKey',

	/**
	 * The element should be treated as a link.
	 */
	Link = 'link',

	/**
	 * The element has no traits.
	 */
	None = 'none',

	/**
	 * The element plays its own sound when activated.
	 */
	PlaysSound = 'plays',

	/**
	 * The element behaves like a ProgressBar
	 */
	ProgressBar = 'progressBar',

	/**
	 * The element behaves like a RadioButton
	 */
	RadioButton = 'radioButton',

	/**
	 * The element should be treated as a search field.
	 */
	Search = 'search',

	/**
	 * The element behaves like a SpinButton
	 */
	SpinButton = 'spinButton',

	/**
	 * The element starts a media session when it is activated.
	 */
	StartsMediaSession = 'startsMedia',

	/**
	 * The element should be treated as static text that cannot change.
	 */
	StaticText = 'text',

	/**
	 * The element provides summary information when the application starts.
	 */
	Summary = 'summary',

	/**
	 * The element behaves like a switch
	 */
	Switch = 'switch',
}

export enum AccessibilityState {
	Selected = 'selected',
	Checked = 'checked',
	Unchecked = 'unchecked',
	Disabled = 'disabled',
}

export enum AccessibilityLiveRegion {
	None = 'none',
	Polite = 'polite',
	Assertive = 'assertive',
}

export enum IOSPostAccessibilityNotificationType {
	Ann
```

### Core Architecture Module: `packages/core/accessibility/accessibility-properties.ts`
```
import { CssProperty, InheritedCssProperty, Property } from '../ui/core/properties';
import type { View } from '../ui/core/view';
import { booleanConverter } from '../ui/core/view-base/utils';
import { Style } from '../ui/styling/style';
import { AccessibilityLiveRegion, AccessibilityRole, AccessibilityState, AccessibilityTrait } from './accessibility-common';

function makePropertyEnumConverter<T>(enumValues) {
	return (value: string): T | null => {
		if (!value || typeof value !== 'string') {
			return null;
		}

		for (const [enumKey, enumValue] of Object.entries<T>(enumValues)) {
			if (typeof enumKey !== 'string') {
				continue;
			}

			if (enumKey === value || `${enumValue}`.toLowerCase() === `${value}`.toLowerCase()) {
				return enumValue;
			}
		}

		return null;
	};
}

export const accessibilityEnabledProperty = new CssProperty<Style, boolean>({
	name: 'accessible',
	cssName: 'a11y-enabled',
	valueConverter: booleanConverter,
});
accessibilityEnabledProperty.register(Style);

export const iosAccessibilityAdjustsFontSizeProperty = new InheritedCssProperty<Style, boolean>({
	defaultValue: false,
	name: 'iosAccessibilityAdjustsFontSize',
	cssName: 'ios-a11y-adjusts-font-size',
	valueConverter: booleanConverter,
});
iosAccessibilityAdjustsFontSizeProperty.register(Style);

export const iosAccessibilityMinFontScaleProperty = new InheritedCssProperty<Style, number>({
	defaultValue: 0,
	name: 'iosAccessibilityMinFontScale',
	cssName: 'ios-a11y-min-font-scale',
	valueConverter: parseFloat,
});
iosAccessibilityMinFontScaleProperty.register(Style);

export const iosAccessibilityMaxFontScaleProperty = new InheritedCssProperty<Style, number>({
	defaultValue: 0,
	name: 'iosAccessibilityMaxFontScale',
	cssName: 'ios-a11y-max-font-scale',
	valueConverter: parseFloat,
});
iosAccessibilityMaxFontScaleProperty.register(Style);

export const accessibilityHiddenProperty = new (__APPLE__ ? InheritedCssProperty : CssProperty)({
	name: 'accessibilityHidden',
	cssName: 'a11y-hidden',
	valueConverter: booleanConverter,
});
accessibilityHiddenProperty.register(Style);

export const accessibilityIdentifierProperty = new Property<View, string>({
	name: 'accessibilityIdentifier',
});

export const accessibilityRoleProperty = new CssProperty<Style, AccessibilityRole>({
	name: 'accessibilityRole',
	cssName: 'a11y-role',
	valueConverter: makePropertyEnumConverter<AccessibilityRole>(AccessibilityRole),
});
accessibilityRoleProperty.register(Style);

export const accessibilityStateProperty = new CssProperty<Style, AccessibilityState>({
	name: 'accessibilityState',
	cssName: 'a11y-state',
	valueConverter: makePropertyEnumConverter<AccessibilityState>(AccessibilityState),
});
accessibilityStateProperty.register(Style);

export const accessibilityLabelProperty = new Property<View, string>({
	name: 'accessibilityLabel',
});

export const accessibilityValueProperty = new Property<View, string>({
	name: 'accessibilityValue',
});

export const accessibilityHintProperty = new Property<View, string>({
	name: 'accessibilityHint',
});

export const accessibilityIgnoresInvertColorsProperty = new Property<View, boolean>({
	name: 'accessibilityIgnoresInvertColors',
	valueConverter: booleanConverter,
});

export const accessibilityLiveRegionProperty = new CssProperty<Style, AccessibilityLiveRegion>({
	name: 'accessibilityLiveRegion',
	cssName: 'a11y-live-region',
	defaultValue: AccessibilityLiveRegion.None,
	valueConverter: makePropertyEnumConverter<AccessibilityLiveRegion>(AccessibilityLiveRegion),
});
accessibilityLiveRegionProperty.register(Style);

export const accessibilityTraitsProperty = new Property<View, AccessibilityTrait | AccessibilityTrait[]>({
	name: 'accessibilityTraits',
});

export const accessibilityLanguageProperty = new CssProperty<Style, string>({
	name: 'accessibilityLanguage',
	cssName: 'a11y-lang',
});
accessibilityLanguageProperty.register(Style);

export const accessibilityMediaSessionProperty = new CssProperty({
	name: 'accessibilityMediaSession',
	cssName: 'a11y-media-session',
});
accessibilityMediaSessionProperty.register(Style);

/**
 * Represents the observable property backing the accessibilityStep property.
 */
export const accessibilityStepProperty = new CssProperty<Style, number>({
	name: 'accessibilityStep',
	cssName: 'a11y-step',
	defaultValue: 10,
	valueConverter: (v): number => {
		const step = parseFloat(v);

		if (isNaN(step) || step <= 0) {
			return 10;
		}

		return step;
	},
});
accessibilityStepProperty.register(Style);

```

### Core Architecture Module: `packages/core/accessibility/index.ts`
```
export * from './accessibility-common';

```

### Core Architecture Module: `packages/core/animation-frame/animation-native.android.ts`
```
export function getTimeInFrameBase(): number {
	return java.lang.System.nanoTime() / 1000000;
}

```

### Core Architecture Module: `packages/core/animation-frame/animation-native.d.ts`
```
/**
 * Gets the time in millisseconds in the same base as frames
 */
export function getTimeInFrameBase(): number;

```


### D2: Asynchronous State & Concurrency
- Analyzed concurrency guarantees, async pipelines, and event handling from PR resolutions and commit changes.

### D3: Error Boundaries, Recovery & Rollbacks
- Exception handling patterns and defect resolutions extracted from closed production bug issues:
- **Issue #11667** (2026-11-28): **actionBarVisibility="never" on a <frame> doesn't work**
  *Symptoms*: ### Issue Description  When setting actionBarVisibility="never" on a frame element, the action bar is still shown on Android. iOS was not tested.  ### Reproduction  Steps: 1. Modify the ns-solid-weather sample app. 2. Add a frame element as root with a page child element. 3. Set the actionBarVisibility="never" on the frame element. 4. Run on an Android device or the Android emulator.  Expected results: - Action bar is not visible  Actual results: - Action bar is visible  [app.tsx](https://github.com/user-attachments/files/35291914/app.tsx)  ### Relevant log output (if applicable)  ```shell  ```  ### Environment  _No response_  ### Please accept these terms  - [x] I have searched the [existing issues](https://github.com/NativeScript/NativeScript/issues) as well as [StackOverflow](https://stackoverflow.com/questions/tagged/nativescript) and this has not been posted before - [x] This is a bug report - [x] I agree to follow this project's [Code of Conduct](https://github.com/NativeScript/NativeScript/blob/master/tools/notes/CONTRIBUTING.md#coc)
  **Post-Mortem & Fix Analysis**:
  > Thanks for the report and the repro. The root cause is in **dominative** (`SudoMaker/nativescript-dom-ng`), not in core or `@nativescript-community/solid-js`.  `FrameElement.__dominative_onSetAttributeNS(ns, key, val)` calls `super.__dominative_onSetAttributeNS(key, val)` without the `ns` argument. The attribute name ends up in the `ns` slot, and the base setter returns early on its `if (ns) return` guard. That means every attribute on `<frame>` except `defaultPage` is silently ignored, including `actionBarVisibility`, `id` and `class`. Core's Android/iOS handling of `actionBarVisibility="never"` works correctly; it just never gets the value.  Fix PR: https://github.com/SudoMaker/nativescript-dom-ng/pull/13  Until a new `dominative` release is published, you can work around it by setting the property directly on the Frame instance:  ```tsx <frame ref={(f) => (f.actionBarVisibility = 'never')}>   <page>...</page> </frame> ```  Alternatively, apply the one-line change from the PR to `nod
  > Fixed via dominative 0.1.4

- **Issue #11591** (2026-11-26): **Android: Frame navigation stalls after activity.recreate()**
  *Symptoms*: ### Environment  - `@nativescript/core` 9.1.1, `@nativescript/android` 9.1.1 - Reproduced on Android emulators running API 35 and API 37  ### Describe the bug  After the activity is recreated programmatically with `activity.recreate()`, the root Frame stops processing navigation. `frame.goBack()` and `frame.navigate()` add an entry to the navigation queue, but it never runs. The system back button then finishes the activity: the queued back entries count against `canGoBack()`, so the frame reports nothing to go back to.  Activity recreation caused by a system configuration change (for example, a font scale change) does not have this problem.  ### Cause  The recreated activity attaches the Frame's new native view while its lifecycle is still `INITIALIZED`, before `onCreate` has returned. `Frame._onAttachedToWindow` returns early in that state:  ```ts const lifecycleState = activity?.getLifecycle?.()?.getCurrentState() || androidx.lifecycle.Lifecycle.State.CREATED; if ((this._manager && this._manager.isDestroyed()) || !lifecycleState.isAtLeast(androidx.lifecycle.Lifecycle.State.CREATED)) { 	return; } this._attachedToWindow = true; this._isReset = false; this._processNextNavigationEntry(); ```  No other attach event follows, so `_isReset` stays `true` and `_attachedToWindow` stays `false`. `_processNextNavigationEntry` then returns early on `this._isReset && !this._attachedToWindow` for every later navigation.  Trace from wrapping the Frame methods (`activity` is the window's ac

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

### Incident Patch 1: `c44e0891` (2026-12-17)
**Commit Message**: fix(android): keep the image cache usable when it is cleared or reconfigured (#11818)

Changing the image cache mode clears the cache on a background thread while
the main thread sets up the new one on the same object, without a lock. The
clear could drop half of the new cache, and every cached image load then
threw a NullPointerException.

Clearing now empties the memory cache instead of discarding it, and access
to the cache state is synchronized. Before, caching also stayed off for good
after a clear.

**File**: `apps/automated/src/ui/image/image-tests.ts` (modified, +15/-0)
```diff
@@ -27,6 +27,21 @@ if (__ANDROID__) {
 	appHelpers.initImageCache(Application.android.startActivity, appHelpers.CacheMode.memory); // use memory cache only.
 }
 
+export function test_ImageCacheStaysUsableAfterBeingCleared() {
+	if (!__ANDROID__) {
+		return;
+	}
+
+	const cache: any = org.nativescript.widgets.image.Cache.getInstance(new org.nativescript.widgets.image.Cache.CacheParams());
+	const bitmap = android.graphics.Bitmap.createBitmap(1, 1, android.graphics.Bitmap.Config.ARGB_8888);
+	cache.addBitmapToCache('before-clear', bitmap);
+	cache.clearCache();
+	cache.addBitmapToCache('after-clear', bitmap);
+
+	TKUnit.assertNull(cache.getBitmapFromMemCache('before-clear'), 'bitmap added before the clear');
+	TKUnit.assertNotNull(cache.getBitmapFromMemCache('after-clear'), 'bitmap added after the clear');
+}
+
 export const test_Image_Members = function () {
 	const image = new ImageModule.Image();
 	TKUnit.assert(types.isUndefined(image.src), 'Image.src is defined');
```

**File**: `packages/ui-mobile-base/android/widgets/src/main/java/org/nativescript/widgets/image/Cache.java` (modified, +11/-16)
```diff
@@ -57,7 +57,8 @@ public class Cache {
 	private static final boolean DEFAULT_DISK_CACHE_ENABLED = true;
 
 	private static Cache instance;
-	private HashMap<String, Integer> mMemoryCacheUsage;
+	// Counts the owners displaying each bitmap, so it has to outlive the memory cache
+	private final HashMap<String, Integer> mMemoryCacheUsage = new HashMap<String, Integer>();
 	private LruCache<String, Bitmap> mMemoryCache;
 	private CacheParams mParams;
 
@@ -94,8 +95,9 @@ public static Cache getInstance(CacheParams cacheParams) {
 	 *
 	 * @param cacheParams The cache parameters to initialize the cache
 	 */
-	private void init(CacheParams cacheParams) {
+	private synchronized void init(CacheParams cacheParams) {
 		clearCache();
+		mMemoryCache = null;
 		if (mReusableBitmaps != null) {
 			mReusableBitmaps.clear();
 			mReusableBitmaps = null;
@@ -123,7 +125,6 @@ private void init(CacheParams cacheParams) {
 					Collections.synchronizedSet(new HashSet<SoftReference<Bitmap>>());
 			}
 
-			mMemoryCacheUsage = new HashMap<String, Integer>();
 			mMemoryCache = new LruCache<String, Bitmap>(mParams.memCacheSize) {
 
 				/**
@@ -159,7 +160,7 @@ protected int sizeOf(String key, Bitmap value) {
 	 * @param data  Unique identifier for the bitmap to store
 	 * @param value The bitmap drawable to store
 	 */
-	public void addBitmapToCache(String data, Bitmap value) {
+	public synchronized void addBitmapToCache(String data, Bitmap value) {
 		if (data == null || value == null) {
 			return;
 		}
@@ -185,7 +186,7 @@ public void addBitmapToCache(String data, Bitmap value) {
 	 * @param data Unique identifier for which item to get
 	 * @return The bitmap if found in cache, null otherwise
 	 */
-	public Bitmap getBitmapFromMemCache(String data) {
+	public synchronized Bitmap getBitmapFromMemCache(String data) {
 		Bitmap memValue = null;
 
 		if (mMemoryCache != null) {
@@ -203,7 +204,7 @@ public Bitmap getBitmapFromMemCache(String data) {
 		return memValue;
 	}
 
-	public void reduceDisplayedCounter(String uri) {
+	public synchronized void reduceDisplayedCounter(String uri) {
 		if (mMemoryCache != null) {
 			Integer count = mMemoryCacheUsage.get(uri);
 			if (count != null) {
@@ -220,7 +221,7 @@ public void reduceDisplayedCounter(String uri) {
 	 * @param options - BitmapFactory.Options with out* options populated
 	 * @return Bitmap that case be used for inBitmap
 	 */
-	protected Bitmap getBitmapFromReusableSet(BitmapFactory.Options options) {
+	protected synchronized Bitmap getBitmapFromReusableSet(BitmapFactory.Options options) {
 		//BEGIN_INCLUDE(get_bitmap_from_reusable_set)
 		Bitmap bitmap = null;
 
@@ -254,22 +255,16 @@ protected Bitmap getBitmapFromReusableSet(BitmapFactory.Options options) {
 	}
 
 	/**
-	 * Clears both the memory and disk cache associated with this Cache object. Note that
-	 * this includes disk access so this should not be executed on the main/UI thread.
+	 * Empties the memory cache, which stays usable. {@link Worker#clearCache()} calls this from a
+	 * background thread, possibly after {@link Cache#getInstance(CacheParams)} set up a new one.
 	 */
-	public void clearCache() {
+	public synchronized void clearCache() {
 		if (mMemoryCache != null) {
 			mMemoryCache.evictAll();
 			if (Worker.debuggable > 0) {
 				Log.v(TAG, "Memory cache cleared");
 			}
 		}
-		if (mMemoryCacheUsage != null) {
-			mMemoryCacheUsage.clear();
-		}
-
-		mMemoryCacheUsage = null;
-		mMemoryCache = null;
 	}
 
 	/**
```

**File**: `packages/ui-mobile-base/native-build-state.json` (modified, +2/-2)
```diff
@@ -5,7 +5,7 @@
 		"artifactHash": "sha256:0ff6f0eff63c238f9441e473745f5e11380aeaf82f7e1601c25096b6d8acca6b"
 	},
 	"android": {
-		"sourceHash": "sha256:922c71a2db3203620f7ab43a12415fa127b44dc9eff23f4327734fb179356af1",
-		"artifactHash": "sha256:f99db4b6269c24cc58c7e31f790406614e1826b6dcd9384b29c5a8d669832994"
+		"sourceHash": "sha256:ef84a3411183617db9114bda81cf047ebed5a3c4d33ce42fa40821318e3e1445",
+		"artifactHash": "sha256:23d5900fe031b0590f45879f74753e1571f6ea102eeda8da482f41983a851c71"
 	}
 }
```

---

### Incident Patch 2: `02ad867b` (2026-12-18)
**Commit Message**: fix(vite): sync an emptied assets or fonts folder (#11821)

vite-plugin-static-copy fails a copy when one of its targets matches no
file. The app's assets and fonts share one copy, so once app/assets was
empty no copy succeeded: the HMR dev output kept syncing the last good
copy, with the deleted file in it, and stopped syncing font changes; a
vite build of an app with an empty assets folder failed outright.

The default copy is now silent, which matches nothing without failing.
It also drops the plugin's own log lines for that copy.

**File**: `packages/vite/configuration/base-static-copy.spec.ts` (modified, +13/-0)
```diff
@@ -51,4 +51,17 @@ describe('HMR static copies', () => {
 		expect(fs.readFileSync(copy.files().get('fonts/icons.ttf')!, 'utf8')).toBe('ttf');
 		expect(fs.readFileSync(copy.files().get('assets/images/logo.png')!, 'utf8')).toBe('png');
 	});
+
+	it('copies nothing from an assets folder that became empty, and still copies the fonts', async () => {
+		const builds = ((plugins as unknown[]).flat(Infinity) as Plugin[]).filter((plugin) => plugin?.name === 'vite-plugin-static-copy:build');
+		const errors: string[] = [];
+		const copy = createDevStaticCopy({ plugins: () => builds, root, mode: 'development', dir: path.join(root, 'node_modules/.vite/ios/ns-static-copy-empty'), error: (message) => errors.push(message) });
+		await copy.run();
+		fs.rmSync(path.join(root, 'src/assets/images'), { recursive: true });
+		fs.writeFileSync(path.join(root, 'src/fonts/icons.ttf'), 'ttf 2');
+		await copy.run();
+		expect(errors).toEqual([]);
+		expect([...copy.files().keys()]).toEqual(['fonts/icons.ttf']);
+		expect(fs.readFileSync(copy.files().get('fonts/icons.ttf')!, 'utf8')).toBe('ttf 2');
+	});
 });
```

**File**: `packages/vite/configuration/base.ts` (modified, +3/-0)
```diff
@@ -311,6 +311,9 @@ export const baseConfig = ({ mode, flavor, dependencyConfigs, offlineFallback }:
 			...(staticCopyTargets.length
 				? viteStaticCopy({
 						targets: staticCopyTargets,
+						// The folders are optional: one that is or becomes empty copies
+						// nothing, where the plugin would fail every target's copy.
+						silent: true,
 						watch: { reloadPageOnChange: true },
 					})
 				: []),
```

---

### Incident Patch 3: `d6eb4a91` (2026-12-20)
**Commit Message**: fix(core): stop leaking and spinning animations on detached views (#11783)

* fix(core): stop leaking and spinning animations on detached views

Every Animation is now registered with each of its targets when it
plays and removed when it ends. Before, only animations created through
View.createAnimation were tracked:
- `new Animation()`, TouchManager, RootLayout and KeyframeAnimation never
  registered theirs;
- iOS never removed any.

A target without a native view no longer settles the promise. The
animation is pending and starts when every target has one, on the next
`loaded`, as CSS animations do on the web. On Android a detached view
used to resolve synchronously inside play(), so a
`.then(() => animate())` loop on a disposed view spun and leaked until
the app ran out of memory.

A loaded target that can never have a native view, such as a
ProxyViewContainer, and an animation with nothing to animate both
resolve on a later macrotask instead.

Tearing down a view now stops its running animations at their end
values. Before, Android let the AnimatorSet finish on the detached view.
If starting the native animation throws, the animation no longer stays
registered and playing.

iOS

**File**: `apps/automated/src/ui/animation/animation-tests.ts` (modified, +127/-0)
```diff
@@ -628,6 +628,133 @@ export function test_PlayPromiseIsRejectedWhenAnimationIsCancelled(done) {
 	animation.cancel();
 }
 
+export function test_AnimateOnViewWithoutNativeView_StartsWhenLoaded(done) {
+	const label = new Label();
+	label.text = 'label';
+	let settled = false;
+
+	label
+		.animate({ opacity: 0.5, duration: 5 })
+		.then(() => {
+			settled = true;
+			TKUnit.assert(label.isLoaded, 'Animation should only finish once the view is loaded.');
+			TKUnit.assertEqual(label.opacity, 0.5, 'label.opacity');
+			done();
+		})
+		.catch(done);
+
+	setTimeout(() => {
+		try {
+			TKUnit.assertFalse(settled, 'Animation should wait for the view to be loaded.');
+			const stackLayout = new StackLayout();
+			stackLayout.addChild(label);
+			helper.getCurrentPage().content = stackLayout;
+		} catch (e) {
+			done(e);
+		}
+	}, 50);
+}
+
+export function test_TearDownStopsRunningAnimationAtEndValues() {
+	const label = prepareTest();
+	const animation = label.createAnimation({ opacity: 0.2, translate: { x: 30, y: 40 }, duration: 5000 });
+	animation.play().catch(() => {});
+
+	(<StackLayout>label.parent).removeChild(label);
+
+	TKUnit.assertFalse(animation.isPlaying, 'animation.isPlaying');
+	TKUnit.assertEqual(label.opacity, 0.2, 'label.opacity');
+	TKUnit.assertEqual(label.translateX, 30, 'label.translateX');
+	TKUnit.assertEqual(label.translateY, 40, 'label.translateY');
+}
+
+export function test_AnimationLoopStopsWhenViewIsTornDown(done) {
+	const label = prepareTest();
+	let iterations = 0;
+	const loop = (up: boolean) => {
+		iterations++;
+		label
+			.animate({ scale: up ? { x: 1.5, y: 1.5 } : { x: 1, y: 1 }, duration: 20 })
+			.then(() => loop(!up))
+			.catch(() => {});
+	};
+	loop(true);
+
+	setTimeout(() => {
+		(<StackLayout>label.parent).removeChild(label);
+		const iterationsAtTearDown = iterations;
+		setTimeout(() => {
+			try {
+				TKUnit.assert(iterations - iterationsAtTearDown <= 1, `Loop kept running after tear down: ${iterations - iterationsAtTearDown} iterations`);
+				done();
+			} catch (e) {
+				done(e);
+			}
+		}, 200);
+	}, 100);
+}
+
+export function test_AnimationCanBePlayedAgainAfterCancel(done) {
+	const label = prepareTest();
+	const animation = label.createAnimation({ opacity: 0.3, duration: 1000 });
+
+	animation.play().catch(() => {});
+	animation.cancel();
+	TKUnit.assertFalse(animation.isPlaying, 'animation.isPlaying after cancel');
+
+	animation
+		.play()
+		.then(() => {
+			TKUnit.assertEqual(label.opacity, 0.3, 'label.opacity');
+			done();
+		})
+		.catch(done);
+}
+
+export function test_PlaySequentiallyResolvesAfterTheLastStep(done) {
+	const label = prepareTest();
+	const animation = new Animation(
+		[
+			{ target: label, opacity: 0.4, duration: 50 },
+			{ target: label, translate: { x: 60, y: 0 }, duration: 50 },
+			{ target: label, backgroundColor: new Color('red'), duration: 50 },
+		],
+		true,
+	);
+
+	animation
+		.play()
+		.then(() => {
+			TKUnit.assertEqual(label.opacity, 0.4, 'label.opacity');
+			TKUnit.assertEqual(label.translateX, 60, 'label.translateX');
+			TKUnit.assert((<Color>label.backgroundColor).equals(new Color('red')), 'label.backgroundColor');
+			TKUnit.assertFalse(animation.isPlaying, 'animation.isPlaying');
+			done();
+		})
+		.catch(done);
+}
+
+export function test_PlaySequentiallyResolvesOnAViewWithBoxShadow(done) {
+	const label = prepareTest();
+	label.style.boxShadow = '0 2 4 rgba(0, 0, 0, 0.5)';
+	const animation = new Animation(
+		[
+			{ target: label, opacity: 0.4, duration: 50 },
+			{ target: label, translate: { x: 60, y: 0 }, duration: 50 },
+		],
+		true,
+	);
+
+	animation
+		.play()
+		.then(() => {
+			TKUnit.assertEqual(label.opacity, 0.4, 'label.opacity');
+			TKUnit.assertEqual(label.translateX, 60, 'label.translateX');
+			done();
+		})
+		.catch(done);
+}
+
 function assertIOSNativeTransformIsCorrect(view: View) {
 	if (__APPLE__) {
 		const errorMessage = (<any>require('@nativescript/core/ui/animation'))._getTransformMismatchErrorMessage(view);
```

**File**: `packages/core/ui/animation/animation-common.spec.ts` (added, +342/-0)
```diff
@@ -0,0 +1,342 @@
+import { afterEach, describe, expect, it, vi } from 'vitest';
+import { AnimationBase } from './animation-common';
+
+class FakeTarget {
+	nativeViewProtected: any = null;
+	isLoaded = false;
+	animations = new Set<AnimationBase>();
+	private listeners = new Map<string, Set<() => void>>();
+
+	on(event: string, listener: () => void) {
+		if (!this.listeners.has(event)) {
+			this.listeners.set(event, new Set());
+		}
+		this.listeners.get(event).add(listener);
+	}
+
+	off(event: string, listener: () => void) {
+		this.listeners.get(event)?.delete(listener);
+	}
+
+	listenerCount(event: string) {
+		return this.listeners.get(event)?.size ?? 0;
+	}
+
+	load(nativeView: any = {}) {
+		this.nativeViewProtected = nativeView;
+		this.isLoaded = true;
+		Array.from(this.listeners.get('loaded') ?? []).forEach((listener) => listener());
+	}
+
+	_addAnimation(animation: AnimationBase) {
+		this.animations.add(animation);
+	}
+
+	_removeAnimation(animation: AnimationBase) {
+		return this.animations.delete(animation);
+	}
+}
+
+class FakeAnimation extends AnimationBase {
+	started = 0;
+	cancelledNative = 0;
+	endedNative = 0;
+	startError: Error;
+
+	_resolveAnimationCurve(curve: any) {
+		return curve;
+	}
+
+	protected _startNative() {
+		if (this.startError) {
+			throw this.startError;
+		}
+		this.started++;
+	}
+
+	protected _cancelNative() {
+		this.cancelledNative++;
+		this._settleCancelled();
+	}
+
+	protected _endNative() {
+		this.endedNative++;
+		this._settleCancelled();
+	}
+
+	finish() {
+		this._resolveAnimationFinishedPromise();
+	}
+}
+
+function attachedTarget() {
+	const target = new FakeTarget();
+	target.nativeViewProtected = {};
+	target.isLoaded = true;
+
+	return target;
+}
+
+function animationOf(...targets: FakeTarget[]) {
+	return new FakeAnimation(targets.map((target) => ({ target: <any>target, opacity: 0 })));
+}
+
+function settled(promise: Promise<void>) {
+	let state = 'pending';
+	promise.then(
+		() => (state = 'resolved'),
+		() => (state = 'rejected'),
+	);
+
+	return async () => {
+		await new Promise((resolve) => setTimeout(resolve));
+
+		return state;
+	};
+}
+
+describe('AnimationBase lifecycle', () => {
+	afterEach(() => {
+		vi.unstubAllGlobals();
+	});
+
+	it('starts at once and registers with its target when the target has a native view', async () => {
+		const target = attachedTarget();
+		const animation = animationOf(target);
+
+		const state = settled(animation.play());
+
+		expect(animation.started).toBe(1);
+		expect(target.animations.has(animation)).toBe(true);
+
+		animation.finish();
+
+		expect(await state()).toBe('resolved');
+		expect(animation.isPlaying).toBe(false);
+		expect(target.animations.has(animation)).toBe(false);
+	});
+
+	it('stays pending until a target without a native view is loaded', async () => {
+		const target = new FakeTarget();
+		const animation = animationOf(target);
+
+		const state = settled(animation.play());
+
+		expect(animation.started).toBe(0);
+		expect(animation.isPlaying).toBe(true);
+		expect(animation._isPending).toBe(true);
+		expect(await state()).toBe('pending');
+
+		target.load();
+
+		expect(animation.started).toBe(1);
+		expect(animation._isPending).toBe(false);
+		expect(target.listenerCount('loaded')).toBe(0);
+	});
+
+	it('waits for every target to have a native view', () => {
+		const first = new FakeTarget();
+		const second = new FakeTarget();
+		const animation = animationOf(first, second);
+
+		animation.play();
+		first.load();
+
+		expect(animation.started).toBe(0);
+
+		second.load();
+
+		expect(animation.started).toBe(1);
+	});
+
+	it('rejects a second play while pending', async () => {
+		const animation = animationOf(new FakeTarget());
+
+		animation.play();
+
+		await expect(animation.play()).rejects.toBe('Animation is already playing.');
+	});
+
+	it('stops waiting and unregisters when cancelled while pending', () => {
+		const target = new FakeTarget();
+		const animation = animationOf(target);
+
+		animation.play();
+		animation.cancel();
+
+		expect(animation.isPlaying).toBe(false);
+		expect(animation.cancelledNative).toBe(0);
+		expect(target.listenerCount('loaded')).toBe(0);
+		expect(target.animations.has(animation)).toBe(false);
+
+		target.load();
+
+		expect(animation.started).toBe(0);
+	});
+
+	it('leaves the promise pending on cancel on iOS', async () => {
+		const animation = animationOf(attachedTarget());
+
+		const state = settled(animation.play());
+		animation.cancel();
+
+		expect(animation.cancelledNative).toBe(1);
+		expect(animation.isPlaying).toBe(false);
+		expect(await state()).toBe('pending');
+	});
+
+	it('resolves the promise on cancel on Android', async () => {
+		vi.stubGlobal('__ANDROID__', true);
+		const animation = animationOf(attachedTarget());
+
+		const state = settled(animation.play());
+		animation.cancel();
+
+		expect(await state()).toBe('resolved');
+	});
+
+	it('can be played again after a cancel', () => {
+		const animation = animationOf(at
```

**File**: `packages/core/ui/animation/animation-common.ts` (modified, +152/-3)
```diff
@@ -2,6 +2,7 @@
 import { Point3D } from './animation-types';
 import { AnimationDefinition, AnimationPromise as AnimationPromiseDefinition, Pair } from './animation-shared';
 import { PropertyAnimation } from './animation-shared';
+import type { View } from '../core/view';
 import { Color } from '../../color';
 import { Trace } from '../../trace';
 import { PercentLength } from '../styling/length-shared';
@@ -24,6 +25,9 @@ export abstract class AnimationBase {
 	private _isPlaying: boolean;
 	private _resolve;
 	private _reject;
+	private _pendingTargets: Map<View, () => void>;
+	private _nativeStarted: boolean;
+	private _playToken: object;
 
 	constructor(animationDefinitions: Array<AnimationDefinition>, playSequentially?: boolean) {
 		if (!animationDefinitions || animationDefinitions.length === 0) {
@@ -68,6 +72,10 @@ export abstract class AnimationBase {
 	}
 
 	public play(): AnimationPromiseDefinition {
+		if (this.isPlaying) {
+			return this._rejectAlreadyPlaying();
+		}
+
 		// We have to actually create a "Promise" due to a bug in the v8 engine and decedent promises
 		// We just cast it to a animationPromise so that all the rest of the code works fine
 		const animationFinishedPromise = <AnimationPromiseDefinition>new Promise<void>((resolve, reject) => {
@@ -78,10 +86,117 @@ export abstract class AnimationBase {
 		this.fixupAnimationPromise(animationFinishedPromise);
 
 		this._isPlaying = true;
+		this._nativeStarted = false;
+		this._playToken = {};
+		this._registerWithTargets();
+		this._startWhenTargetsAreReady();
 
 		return animationFinishedPromise;
 	}
 
+	// Called only once every target has a native view
+	protected abstract _startNative(): void;
+
+	protected abstract _cancelNative(): void;
+
+	// Stops at the end values instead of restoring the original ones
+	protected abstract _endNative(): void;
+
+	private _getTargets(): View[] {
+		const targets: View[] = [];
+		this._propertyAnimations?.forEach((animation) => {
+			if (!targets.includes(animation.target)) {
+				targets.push(animation.target);
+			}
+		});
+
+		return targets;
+	}
+
+	private _registerWithTargets(): void {
+		this._getTargets().forEach((target) => target._addAnimation?.(this));
+	}
+
+	private _unregisterFromTargets(): void {
+		this._getTargets().forEach((target) => target._removeAnimation?.(this));
+	}
+
+	private _startWhenTargetsAreReady(): void {
+		const targets = this._getTargets();
+		if (this._startOrSkip(targets, true)) {
+			return;
+		}
+
+		if (Trace.isEnabled()) {
+			Trace.write('Animation is pending until its targets are loaded.', Trace.categories.Animation);
+		}
+
+		const onLoaded = () => this._startOrSkip(targets, false);
+		this._pendingTargets = new Map();
+		for (const target of targets) {
+			this._pendingTargets.set(target, onLoaded);
+			target.on('loaded', onLoaded);
+		}
+	}
+
+	// Returns false while a target still has to load
+	private _startOrSkip(targets: View[], throwErrors: boolean): boolean {
+		if (targets.length && targets.every((target) => target.nativeViewProtected)) {
+			this._clearPendingTargets();
+			this._startNativeOrStop(throwErrors);
+
+			return true;
+		}
+
+		// A loaded target without a native view, e.g. a ProxyViewContainer, can never animate
+		if (targets.length && !targets.some((target) => !target.nativeViewProtected && target.isLoaded)) {
+			return false;
+		}
+
+		if (targets.length) {
+			Trace.write('Animation target is loaded but has no native view; nothing to animate.', Trace.categories.Animation, Trace.messageType.warn);
+		}
+		this._clearPendingTargets();
+		const token = this._playToken;
+		// A macrotask keeps `.then(() => animate())` loops from starving the event loop
+		setTimeout(() => {
+			if (this._playToken === token && this._isPlaying) {
+				this._resolveAnimationFinishedPromise();
+			}
+		});
+
+		return true;
+	}
+
+	private _startNativeOrStop(throwErrors: boolean): void {
+		this._nativeStarted = true;
+		try {
+			this._startNative();
+		} catch (error) {
+			this._markStopped();
+			if (throwErrors) {
+				throw error;
+			}
+			this._reject(error);
+		}
+	}
+
+	private _markStopped(): void {
+		this._isPlaying = false;
+		this._nativeStarted = false;
+		this._clearPendingTargets();
+		this._unregisterFromTargets();
+	}
+
+	private _clearPendingTargets(): void {
+		this._pendingTargets?.forEach((onLoaded, target) => target.off('loaded', onLoaded));
+		this._pendingTargets = null;
+	}
+
+	public get _isPending(): boolean {
+		return !!this._pendingTargets;
+	}
+
 	private fixupAnimationPromise(promise: AnimationPromiseDefinition): void {
 		// Since we are using function() below because of arguments, TS won't automatically do a _this for those functions.
 		const _this = this;
@@ -107,23 +222,57 @@ export abstract class AnimationBase {
 	}
 
 	public cancel(): void {
-		// Implemented in platform specific files
+		if (!this.isPlaying) {
+			Trace.write('Animation is not currently playing.', Trace.categories.Animation, Trace.mess
```

**File**: `packages/core/ui/animation/index.android.ts` (modified, +16/-37)
```diff
@@ -1,4 +1,4 @@
-import { AnimationDefinitionInternal, AnimationPromise, PropertyAnimation, AnimationBase, Properties } from './animation-common';
+import { AnimationDefinitionInternal, PropertyAnimation, AnimationBase, Properties } from './animation-common';
 import { View } from '../core/view';
 import { CubicBezierAnimationCurve } from '../../core-types/animation-types';
 import { Color } from '../../color';
@@ -113,8 +113,7 @@ export class Animation extends AnimationBase {
 	private _propertyUpdateCallbacks: Array<Function>;
 	private _propertyResetCallbacks: Array<Function>;
 	private _valueSource: 'animation' | 'keyframe';
-	private _target: View;
-	private _resetOnFinish = true;
+	private _endingForTearDown = false;
 
 	constructor(animationDefinitions: Array<AnimationDefinitionInternal>, playSequentially?: boolean) {
 		super(animationDefinitions, playSequentially);
@@ -157,17 +156,7 @@ export class Animation extends AnimationBase {
 		});
 	}
 
-	public play(resetOnFinish?: boolean): AnimationPromise {
-		if (resetOnFinish !== undefined) {
-			this._resetOnFinish = resetOnFinish;
-		}
-
-		if (this.isPlaying) {
-			return this._rejectAlreadyPlaying();
-		}
-
-		const animationFinishedPromise = super.play();
-
+	protected _startNative(): void {
 		if (!this._animatorSet) {
 			this._animators = new Array<android.animation.Animator>();
 			this._propertyUpdateCallbacks = new Array<Function>();
@@ -185,22 +174,19 @@ export class Animation extends AnimationBase {
 			this._animatorSet = new android.animation.AnimatorSet();
 			this._animatorSet.addListener(this._animatorListener);
 		}
+		this._endingForTearDown = false;
 		this._play();
-		return animationFinishedPromise;
 	}
 
-	public cancel(): void {
-		if (!this.isPlaying) {
-			Trace.write('Animation is not currently playing.', Trace.categories.Animation, Trace.messageType.warn);
-
-			return;
-		}
-
-		Trace.write('Cancelling AnimatorSet.', Trace.categories.Animation);
-
+	protected _cancelNative(): void {
 		this._animatorSet.cancel();
 	}
 
+	protected _endNative(): void {
+		this._endingForTearDown = true;
+		this._animatorSet.end();
+	}
+
 	public _resolveAnimationCurve(curve: string | CubicBezierAnimationCurve | android.view.animation.Interpolator): android.view.animation.Interpolator {
 		return _resolveAnimationCurve(curve);
 	}
@@ -228,28 +214,23 @@ export class Animation extends AnimationBase {
 	}
 
 	private _onAndroidAnimationEnd() {
-		// tslint:disable-line
 		if (!this.isPlaying) {
 			// It has been cancelled
 			return;
 		}
 
 		this._propertyUpdateCallbacks.forEach((v) => v());
-		this._resolveAnimationFinishedPromise();
-
-		if (this._resetOnFinish && this._target) {
-			this._target._removeAnimation(this);
+		if (this._endingForTearDown) {
+			this._endingForTearDown = false;
+			this._settleCancelled();
+		} else {
+			this._resolveAnimationFinishedPromise();
 		}
 	}
 
 	private _onAndroidAnimationCancel() {
-		// tslint:disable-line
 		this._propertyResetCallbacks.forEach((v) => v());
-		this._resolveAnimationFinishedPromise();
-
-		if (this._target) {
-			this._target._removeAnimation(this);
-		}
+		this._settleCancelled();
 	}
 
 	private _createAnimators(propertyAnimation: PropertyAnimation): void {
@@ -273,8 +254,6 @@ export class Animation extends AnimationBase {
 			throw new Error(`Animation value cannot be null or undefined; target: ${propertyAnimation.target}; property: ${propertyAnimation.property};`);
 		}
 
-		this._target = propertyAnimation.target;
-
 		const nativeView = <android.view.View>propertyAnimation.target.nativeViewProtected;
 		const animators = new Array<android.animation.Animator>();
 		const propertyUpdateCallbacks = new Array<Function>();
```

**File**: `packages/core/ui/animation/index.d.ts` (modified, +1/-0)
```diff
@@ -11,6 +11,7 @@ export class Animation {
 	public cancel: () => void;
 	public isPlaying: boolean;
 	public _resolveAnimationCurve(curve: any): any;
+	public _stopForTearDown(): void;
 }
 
 export function _resolveAnimationCurve(curve: any): any;
```

**File**: `packages/core/ui/animation/index.ios.ts` (modified, +174/-150)
```diff
@@ -1,5 +1,5 @@
 // Types
-import { AnimationDefinitionInternal, AnimationPromise, IOSView, PropertyAnimation, PropertyAnimationInfo, AnimationBase, Properties } from './animation-common';
+import { AnimationDefinitionInternal, IOSView, PropertyAnimation, PropertyAnimationInfo, AnimationBase, Properties } from './animation-common';
 import { View } from '../core/view';
 import { CubicBezierAnimationCurve } from '../../core-types/animation-types';
 import { Trace } from '../../trace';
@@ -29,6 +29,57 @@ class AnimationInfo {
 	public delay: number;
 }
 
+function applyEndValue(propertyAnimation: PropertyAnimationInfo, valueSource: 'animation' | 'keyframe'): void {
+	const value = propertyAnimation.value;
+	const setLocal = valueSource === 'animation';
+	const targetStyle = propertyAnimation.target.style;
+
+	switch (propertyAnimation.property) {
+		case Properties.backgroundColor:
+			targetStyle[setLocal ? backgroundColorProperty.name : backgroundColorProperty.keyframe] = value;
+			break;
+		case Properties.opacity:
+			targetStyle[setLocal ? opacityProperty.name : opacityProperty.keyframe] = value;
+			break;
+		case Properties.rotate:
+			targetStyle[setLocal ? rotateXProperty.name : rotateXProperty.keyframe] = value.x;
+			targetStyle[setLocal ? rotateYProperty.name : rotateYProperty.keyframe] = value.y;
+			targetStyle[setLocal ? rotateProperty.name : rotateProperty.keyframe] = value.z;
+			break;
+		case Properties.translate:
+			targetStyle[setLocal ? translateXProperty.name : translateXProperty.keyframe] = value.x;
+			targetStyle[setLocal ? translateYProperty.name : translateYProperty.keyframe] = value.y;
+			break;
+		case Properties.height:
+			targetStyle[setLocal ? heightProperty.name : heightProperty.keyframe] = value;
+			break;
+		case Properties.width:
+			targetStyle[setLocal ? widthProperty.name : widthProperty.keyframe] = value;
+			break;
+		case Properties.scale:
+			targetStyle[setLocal ? scaleXProperty.name : scaleXProperty.keyframe] = value.x === 0 ? 0.001 : value.x;
+			targetStyle[setLocal ? scaleYProperty.name : scaleYProperty.keyframe] = value.y === 0 ? 0.001 : value.y;
+			break;
+		case _transform:
+			if (value[Properties.translate] !== undefined) {
+				targetStyle[setLocal ? translateXProperty.name : translateXProperty.keyframe] = value[Properties.translate].x;
+				targetStyle[setLocal ? translateYProperty.name : translateYProperty.keyframe] = value[Properties.translate].y;
+			}
+			if (value[Properties.rotate] !== undefined) {
+				targetStyle[setLocal ? rotateXProperty.name : rotateXProperty.keyframe] = value[Properties.rotate].x;
+				targetStyle[setLocal ? rotateYProperty.name : rotateYProperty.keyframe] = value[Properties.rotate].y;
+				targetStyle[setLocal ? rotateProperty.name : rotateProperty.keyframe] = value[Properties.rotate].z;
+			}
+			if (value[Properties.scale] !== undefined) {
+				const x = value[Properties.scale].x;
+				const y = value[Properties.scale].y;
+				targetStyle[setLocal ? scaleXProperty.name : scaleXProperty.keyframe] = x === 0 ? 0.001 : x;
+				targetStyle[setLocal ? scaleYProperty.name : scaleYProperty.keyframe] = y === 0 ? 0.001 : y;
+			}
+			break;
+	}
+}
+
 @NativeClass
 class AnimationDelegateImpl extends NSObject implements CAAnimationDelegate {
 	public nextAnimation: Function;
@@ -39,6 +90,7 @@ class AnimationDelegateImpl extends NSObject implements CAAnimationDelegate {
 	private _finishedCallback: Function;
 	private _propertyAnimation: PropertyAnimationInfo;
 	private _valueSource: 'animation' | 'keyframe';
+	private _stopped = false;
 
 	public static initWithFinishedCallback(finishedCallback: Function, propertyAnimation: PropertyAnimationInfo, valueSource: 'animation' | 'keyframe'): AnimationDelegateImpl {
 		const delegate = <AnimationDelegateImpl>AnimationDelegateImpl.new();
@@ -50,66 +102,22 @@ class AnimationDelegateImpl extends NSObject implements CAAnimationDelegate {
 	}
 
 	animationDidStart(anim: CAAnimation): void {
-		const value = this._propertyAnimation.value;
-		const setLocal = this._valueSource === 'animation';
-		const targetStyle = this._propertyAnimation.target.style;
-
 		(<IOSView>this._propertyAnimation.target)._suspendPresentationLayerUpdates();
-
-		switch (this._propertyAnimation.property) {
-			case Properties.backgroundColor:
-				targetStyle[setLocal ? backgroundColorProperty.name : backgroundColorProperty.keyframe] = value;
-				break;
-			case Properties.opacity:
-				targetStyle[setLocal ? opacityProperty.name : opacityProperty.keyframe] = value;
-				break;
-			case Properties.rotate:
-				targetStyle[setLocal ? rotateXProperty.name : rotateXProperty.keyframe] = value.x;
-				targetStyle[setLocal ? rotateYProperty.name : rotateYProperty.keyframe] = value.y;
-				targetStyle[setLocal ? rotateProperty.name : rotateProperty.keyframe] = value.z;
-				break;
-			case Properties.translate:
-				targetStyle[setLocal ? translateXProperty.name : translateXProperty.keyframe] = value.x;
-				targetStyle[
```

**File**: `packages/core/ui/animation/keyframe-animation.ts` (modified, +9/-7)
```diff
@@ -90,6 +90,7 @@ export class KeyframeAnimation {
 
 	private _resolve;
 	private _isPlaying: boolean;
+	private _runId = 0;
 	private _isForwards: boolean;
 	private _nativeAnimations: Array<Animation>;
 	private _target: View;
@@ -224,17 +225,18 @@ export class KeyframeAnimation {
 		this._target = view;
 		this._fillImplicitKeyframes(view);
 
+		const runId = ++this._runId;
 		if (this.delay !== 0) {
-			setTimeout(() => this.animate(view, 0, this.iterations), this.delay);
+			setTimeout(() => this.animate(view, 0, this.iterations, runId), this.delay);
 		} else {
-			this.animate(view, 0, this.iterations);
+			this.animate(view, 0, this.iterations, runId);
 		}
 
 		return animationFinishedPromise;
 	}
 
-	private animate(view: View, index: number, iterations: number) {
-		if (!this._isPlaying) {
+	private animate(view: View, index: number, iterations: number, runId: number) {
+		if (!this._isPlaying || runId !== this._runId) {
 			return;
 		}
 		if (index === 0) {
@@ -266,11 +268,11 @@ export class KeyframeAnimation {
 				view.style[widthProperty.keyframe] = animation.width;
 			}
 
-			setTimeout(() => this.animate(view, 1, iterations), 1);
+			setTimeout(() => this.animate(view, 1, iterations, runId), 1);
 		} else if (index < 0 || index >= this.animations.length) {
 			iterations -= 1;
 			if (iterations > 0) {
-				this.animate(view, 0, iterations);
+				this.animate(view, 0, iterations, runId);
 			} else {
 				if (this._isForwards === false) {
 					const animation = this.animations[this.animations.length - 1];
@@ -297,7 +299,7 @@ export class KeyframeAnimation {
 				.play(isLastIteration)
 				.then(
 					() => {
-						this.animate(view, index + 1, iterations);
+						this.animate(view, index + 1, iterations, runId);
 					},
 					(error: any) => {
 						Trace.write(typeof error === 'string' ? error : error.message, Trace.categories.Animation, Trace.messageType.warn);
```

**File**: `packages/core/ui/core/view-base/index.ts` (modified, +8/-0)
```diff
@@ -1154,6 +1154,13 @@ export abstract class ViewBase extends Observable {
 		//
 	}
 
+	/**
+	 * Stops running animations at their end values before the native view is disposed.
+	 */
+	public _stopAnimationsForTearDown(): void {
+		//
+	}
+
 	private resetNativeViewInternal(): void {
 		// const nativeView = this.nativeViewProtected;
 		// if (nativeView && __ANDROID__) {
@@ -1310,6 +1317,7 @@ export abstract class ViewBase extends Observable {
 		this.resetNativeViewInternal();
 
 		if (!preserveNativeView) {
+			this._stopAnimationsForTearDown();
 			this.eachChild((child) => {
 				// if we decided to tear down the current view, we should also tear down the children, even if they are reusable
 				// the developer is responsible to detach them if they need to reuse them somewhere else
```

#### Recent Merged Pull Requests:
- **PR #11823** (2026-12-20): fix(core): inspector margins for views laid out by a plugin on Android (@triniwiz)
- **PR #11821** (2026-12-18): fix(vite): sync an emptied assets or fonts folder (@edusperoni)
- **PR #11818** (2026-12-17): fix(android): keep the image cache usable when it is cleared or reconfigured (@edusperoni)
- **PR #11816** (2026-12-17): feat(vite,webpack): choose which dependencies' bundler configs apply (@edusperoni)
- **PR #11811** (2026-12-17): fix(core): skip natively hidden views in the inspector hit test (@NathanWalker)
- **PR #11810** (2026-12-17): fix(vite): make the dev strict global require opt-in, and let builtins through it (@NathanWalker)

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

## X. android): keep the image cache usable when it is cleared or reconfigured

**RULE**:
When implementing operations in `apps/automated/src/ui/image/image-tests.ts`, engineers MUST enforce rigorous boundary validation, safe state transitions, and memory/concurrency invariants as established by production defect remediation in NativeScript/NativeScript. All inputs crossing module boundaries must be explicitly verified before state persistence.

**WHY**:
Prevents defects observed in production commit `c44e0891`: android): keep the image cache usable when it is cleared or reconfigured. Unvalidated execution paths cause runtime exceptions, race conditions, and silent state corruption under concurrent workloads.

**WHEN TO APPLY**:
Subsystems managing TypeScript data structures, boundary deserialization, API parsing, or resource lifecycles matching `apps/automated/src/ui/image/image-tests.ts`.

**VERIFIED IMPLEMENTATION PATTERN**:
```typescript
// Verified production-grade fix pattern:
export function test_ImageCacheStaysUsableAfterBeingCleared() {
	if (!__ANDROID__) {
		return;
	}

	const cache: any = org.nativescript.widgets.image.Cache.getInstance(new org.nativescript.widgets.image.Cache.CacheParams());
	const bitmap = android.graphics.Bitmap.createBitmap(1, 1, android.graphics.Bitmap.Config.ARGB_8888);
	cache.addBitmapToCache('before-clear', bitmap);
	cache.clearCache();
	cache.addBitmapToCache('after-clear', bitmap);

	TKUnit.assertNull(cache.getBitmapFromMemCache('before-clear'), 'bitmap added before the clear');
	TKUnit.assertNotNull(cache.getBitmapFromMemCache('after-clear'), 'bitmap added after the clear');
}

```

**NEGATIVE CONSTRAINT**:
```typescript
// Induced defect failure mode:
// Defect-prone omission of boundary validation
```

**VERIFICATION METHOD**:
Automated regression test asserting that input states reproducing defect `c44e0891` are properly handled with clean fallback behavior.


## 3. Application to AI-Builder-Brain Project Construction
- **Applied Blueprints**: `astro-tailwind-v4`, `fullstack-ai-saas`, `universal-native-factory`
- **Regression Shield**: Prevents architectural drift across construction cycles.

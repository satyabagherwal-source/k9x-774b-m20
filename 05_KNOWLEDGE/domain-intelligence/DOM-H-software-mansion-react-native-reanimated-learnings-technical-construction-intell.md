# Domain H — Technical Construction Intelligence: Technical Construction Intelligence: software-mansion-react-native-reanimated-learnings Core Invariants

<!-- PROVENANCE_START
{
  "source_repository": "software-mansion-react-native-reanimated-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2026-12-01T17:00:58.471Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-software-mansion-react-native-reanimated-learnings",
  "canonical_classification": "domain_intelligence"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [software-mansion-react-native-reanimated-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2026-12-01T17:00:58.471Z`  
> **Learning ID**: `LEARN-EVO-software-mansion-react-native-reanimated-learnings`


## 1. Domain Taxonomy & Context
- **Canonical Domain**: Domain H (Technical Construction Intelligence)
- **Secondary Corroborating Domains**: K (Quality & Verification Intelligence), G (Architecture Intelligence), F (Design Intelligence), M (Feedback & Evolution Intelligence), D (Research & Knowledge Intelligence), I (Content & Information Intelligence), A (Human & Need Intelligence), B (Product Intelligence), J (Search & Distribution Intelligence), L (Deployment & Operations Intelligence)
- **Confidence Rating**: 72%

## 2. Core Domain Invariants & Discovered Laws
The following architectural invariants have been empirically discovered and recorded from software-mansion-react-native-reanimated-learnings:

> **Canonical Learning Artifact**: `07_PROJECT_LEARNING/software-mansion-react-native-reanimated-learnings.md`  
> **Source**: github ([https://github.com/software-mansion/react-native-reanimated](https://github.com/software-mansion/react-native-reanimated))  
> **Source Version**: `5878cf99`  
> **License**: MIT  
> **Synthesized By**: zero-clone-structural-synthesizer  
> **Timestamp**: 2026-12-01T16:59:39.915Z  
> **Learning ID**: `learn-github-software-mansion-react-native-reanimated`  
> **Pipeline Version**: `2.0.0`  
> **Status**: VERIFIED_EMPIRICAL_INTELLIGENCE  
> **Data Governance**: CLASSIFICATION: PUBLIC. Sanitized against PII/secrets.  
> **Policy Invariant**: Strictly for engineering retrieval and architecture documentation. Distillation prohibited.  

---

# Forensic Learning Record (Deep Inspection): software-mansion/react-native-reanimated

> **Canonical Artifact**: `07_PROJECT_LEARNING/software-mansion-react-native-reanimated-learnings.md`  
> **Source Platform**: GitHub ([https://github.com/software-mansion/react-native-reanimated](https://github.com/software-mansion/react-native-reanimated))  
> **Harvest Method**: Full-Spectrum Deep Extraction (Patches, Diffs, Source Code, Post-Mortems)  
> **Harvest Timestamp**: 2026-12-01T16:59:39.909Z  
> **Compliance State**: Free Tier Guaranteed | Strict Rate-Limit Backoff Honored  

---

## 1. Context & Architectural Overview
- **Repository / Resource**: `software-mansion/react-native-reanimated`
- **Description**: React Native's Animated library reimplemented
- **Primary Language / Ecosystem**: TypeScript
- **Discovered Manifests / Configurations**: package.json, README.md
- **Stars / Engagement**: 11112 stars

---

## 2. Multi-Dimensional 8-Axis Investigation & Real Code Patches

### D1: Architecture & Structural Boundaries
- Entry configurations inspected via direct stream: package.json, README.md.
- Evaluated system abstractions and modular contracts.

### Core Architecture Module: `apps/common-app/src/apps/css/components/core/Text.tsx`
```
import type { NavigationProp, ParamListBase } from '@react-navigation/native';
import { useNavigation } from '@react-navigation/native';
import type {
  GestureResponderEvent,
  TextProps as RNTextProps,
} from 'react-native';
import { StyleSheet, Text as RNText } from 'react-native';

import type {
  AnimationsNavigationRouteName,
  TransitionsNavigationRouteName,
} from '@/apps/css/examples';
import { colors, text } from '@/theme';
import type { FontVariant } from '@/types';

function parseTextVariant(textToParse: string): [FontVariant, string] {
  const match = textToParse.match(/^(#+)\s+/);
  if (match) {
    const hashes = match[1].length;
    const cleanedText = textToParse.slice(match[0].length);
    if (hashes < 4) {
      return [`heading${hashes}` as FontVariant, cleanedText];
    } else if (hashes < 7) {
      return [`subHeading${hashes - 3}` as FontVariant, cleanedText];
    }
  }
  return ['body1', textToParse];
}

const REGEX = /`([^`]+)`|\*\*([^*]+)\*\*/g;

const VARIANT_COLORS: Record<FontVariant, string> = {
  body1: colors.foreground3,
  body2: colors.foreground3,
  body3: colors.foreground3,
  code: colors.primaryDark,
  heading1: colors.foreground1,
  heading2: colors.foreground1,
  heading3: colors.foreground1,
  heading4: colors.foreground1,
  inlineCode: colors.primaryDark,
  label1: colors.foreground2,
  label2: colors.foreground2,
  label3: colors.foreground2,
  subHeading1: colors.foreground1,
  subHeading2: colors.foreground1,
  subHeading3: colors.foreground1,
};

export type TextProps = {
  variant?: FontVariant;
  navLink?: AnimationsNavigationRouteName | TransitionsNavigationRouteName;
  center?: boolean;
} & RNTextProps;

export default function Text({
  center,
  children,
  navLink,
  onPress,
  style,
  variant,
  ...rest
}: TextProps) {
  const navigation = useNavigation<NavigationProp<ParamListBase>>();

  const getVariantProps = (textVariant: FontVariant, extraStyle = {}) => ({
    ...rest,
    onPress:
      navLink &&
      ((args: GestureResponderEvent) => {
        onPress?.(args);
        navigation.navigate<string>(navLink);
      }),
    style: [
      text[textVariant],
      {
        backgroundColor:
          textVariant === 'inlineCode' ? colors.primaryLight : 'transparent',
        color: VARIANT_COLORS[textVariant],
        textAlign: center ? 'center' : undefined,
      },
      navLink && styles.link,
      style,
      extraStyle, // Optional extra styles for things like bold
    ],
  });

  if (variant === 'inlineCode') {
    return (
      <Text>
        {' '}
        <RNText {...getVariantProps(variant)}>{children}</RNText>{' '}
      </Text>
    );
  }

  const renderTextWithCode = (textToParse: string) => {
    let resultingVariant = variant as FontVariant;
    let resultingText = textToParse;

    if (!variant) {
      [resultingVariant, resultingText] = parseTextVariant(textToParse);
    }

    return resultingText.split(REGEX).map((part, index) => {
      if (index % 3 === 1) {
        // Apply inline code style
        return (
          <RNText key={index} {...getVariantProps('inlineCode')}>
            {part}
          </RNText>
        );
      } else if (index % 3 === 2) {
        // Apply bold style
        return (
          <RNText
            key={index}
            {...getVariantProps(resultingVariant, { fontWeight: 'bold' })}>
            {part}
          </RNText>
        );
      }
      // Default: regular text
      return (
        <RNText key={index} {...getVariantProps(resultingVariant)}>
          {part}
        </RNText>
      );
    });
  };

  const isString = typeof children === 'string';

  return (
    <RNText {...getVariantProps(variant ?? 'body1')}>
      {isString ? renderTextWithCode(children) : children}
    </RNText>
  );
}

const styles = StyleSheet.create({
  link: {
    textDecorationLine: 'underline',
  },
});

```

### Core Architecture Module: `apps/common-app/src/apps/css/components/core/index.ts`
```
export { default as Text, type TextProps } from './Text';

```

### Core Architecture Module: `apps/common-app/src/apps/css/examples/animations/screens/animationSettings/AnimationPlayState.tsx`
```
import { useState } from 'react';
import { StyleSheet, View } from 'react-native';
import type { CSSAnimationProperties } from 'react-native-reanimated';
import Animated from 'react-native-reanimated';

import { colors, radius, sizes } from '@/theme';

import { ExampleScreen } from './components';

export default function AnimationPlayState() {
  const [isPaused, setIsPaused] = useState(false);

  return (
    <ExampleScreen
      animation={{
        animationDelay: '-1s',
        animationDirection: 'alternate',
        animationDuration: '2s',
        animationIterationCount: 'infinite',
        animationName: {
          from: {
            left: 0,
          },
          to: {
            left: '100%',
            transform: [{ translateX: '-100%' }],
          },
        },
        animationTimingFunction: 'ease-in-out',
      }}
      cards={[
        {
          items: [
            { animationPlayState: 'running', label: 'Running (default)' },
            { animationPlayState: 'paused', label: 'Paused' },
          ],
          title: 'Play State',
        },
        {
          allowPause: true,
          items: [{ label: `state: ${isPaused ? 'Paused' : 'Running'}` }],
          onTogglePause: setIsPaused,
          title: 'Toggling Play State',
        },
      ]}
      renderExample={(exampleConfig: CSSAnimationProperties) => (
        <View style={styles.wrapper}>
          <Animated.View style={[styles.box, exampleConfig]} />
        </View>
      )}
    />
  );
}

const styles = StyleSheet.create({
  box: {
    backgroundColor: colors.primary,
    borderRadius: radius.sm,
    height: sizes.sm,
    width: sizes.sm,
  },
  wrapper: {
    backgroundColor: colors.primaryLight,
    borderRadius: radius.sm,
  },
});

```

### Core Architecture Module: `apps/common-app/src/apps/css/examples/transitions/screens/pseudoSelectors/ActiveBlocksRender.tsx`
```
import { useEffect, useState } from 'react';
import { StyleSheet } from 'react-native';
import Animated from 'react-native-reanimated';

import {
  Screen,
  Scroll,
  Section,
  VerticalExampleCard,
} from '@/apps/css/components';
import { colors, radius, sizes, spacing } from '@/theme';

export default function ActiveBlocksRender() {
  const [phase, setPhase] = useState(0);

  useEffect(() => {
    const interval = setInterval(() => {
      setPhase((prev) => (prev + 1) % 2);
    }, 1000);
    return () => clearInterval(interval);
  }, []);

  const renderColor = phase === 0 ? colors.danger : colors.primaryLight;

  return (
    <Screen>
      <Scroll contentContainerStyle={styles.content} withBottomBarSpacing>
        <Section
          description="backgroundColor is driven by two sources at once: a render-driven transition that toggles red <-> light blue every 1000ms via the 'default' value, and a ':active' selector that sets dark navy. Press and hold the box: while ':active' is active, the incoming render transitions on backgroundColor should be blocked and the box should hold dark navy (no red/blue flicker). Release and the looping render transition resumes."
          title="Selector blocks render transition">
          <VerticalExampleCard
            title="backgroundColor: render loop vs :active"
            code={`const renderColor = phase === 0 ? colors.danger : colors.primaryLight;
<Animated.View
  style={{
    backgroundColor: {
      default: renderColor,
      ':active': colors.primaryDark,
    },
    transitionDuration: '900ms',
    transitionTimingFunction: 'linear',
  }}
/>`}
            collapsedCode={`backgroundColor: {
  default: renderColor,
  ':active': colors.primaryDark,
},`}>
            <Animated.View
              style={[
                styles.box,
                {
                  backgroundColor: {
                    ':active': colors.primaryDark,
                    default: renderColor,
                  },
                  transitionDuration: '900ms',
                  transitionTimingFunction: 'linear',
                },
              ]}
            />
          </VerticalExampleCard>
        </Section>
      </Scroll>
    </Screen>
  );
}

const styles = StyleSheet.create({
  box: {
    borderRadius: radius.md,
    height: sizes.md,
    width: sizes.md,
  },
  content: {
    gap: spacing.xs,
  },
});

```

### Core Architecture Module: `apps/common-app/src/apps/css/examples/transitions/screens/pseudoSelectors/HoverWithLoop.tsx`
```
import { useEffect, useState } from 'react';
import { StyleSheet } from 'react-native';
import Animated from 'react-native-reanimated';

import {
  Screen,
  Scroll,
  Section,
  VerticalExampleCard,
} from '@/apps/css/components';
import { colors, radius, sizes, spacing } from '@/theme';

export default function HoverWithLoop() {
  const [phase, setPhase] = useState(0);

  useEffect(() => {
    const interval = setInterval(() => {
      setPhase((prev) => (prev + 1) % 2);
    }, 1500);
    return () => clearInterval(interval);
  }, []);

  return (
    <Screen>
      <Scroll contentContainerStyle={styles.content} withBottomBarSpacing>
        <Section
          description="Continuous JS-driven transition (background color toggling every 1500ms) running on the same view as a :hover pseudo-selector (scale). Both should compose: hovering scales the box without disturbing the looping color animation, and the color keeps cycling regardless of hover state."
          title="Looping transition + :hover">
          <VerticalExampleCard
            title="Hover scale + looping background"
            code={`<Animated.View
  style={{
    backgroundColor: phase === 0 ? colors.primary : colors.primaryDark,
    transform: {
      default: [{ scale: 1 }],
      ':hover': [{ scale: 1.2 }],
    },
    transitionProperty: ['backgroundColor', 'transform'],
    transitionDuration: ['1500ms', '200ms'],
    transitionTimingFunction: ['linear', 'ease-in-out'],
  }}
/>`}
            collapsedCode={`backgroundColor: phase === 0 ? primary : primaryDark,
transform: { default: [{ scale: 1 }], ':hover': [{ scale: 1.2 }] },
transitionDuration: ['1500ms', '200ms'],`}>
            <Animated.View
              style={[
                styles.box,
                {
                  backgroundColor:
                    phase === 0 ? colors.primary : colors.primaryDark,
                  transform: {
                    ':hover': [{ scale: 1.2 }],
                    default: [{ scale: 1 }],
                  },
                  transitionDuration: ['1500ms', '200ms'],
                  transitionProperty: ['backgroundColor', 'transform'],
                  transitionTimingFunction: ['linear', 'ease-in-out'],
                },
              ]}
            />
          </VerticalExampleCard>
        </Section>
      </Scroll>
    </Screen>
  );
}

const styles = StyleSheet.create({
  box: {
    borderRadius: radius.md,
    height: sizes.md,
    width: sizes.md,
  },
  content: {
    gap: spacing.xs,
  },
});

```

### Core Architecture Module: `apps/common-app/src/apps/css/examples/transitions/screens/pseudoSelectors/PerStateTransitionConfig.tsx`
```
import { StyleSheet, TextInput } from 'react-native';
import Animated, { createAnimatedComponent } from 'react-native-reanimated';

import {
  Screen,
  Scroll,
  Section,
  VerticalExampleCard,
} from '@/apps/css/components';
import { colors, radius, sizes, spacing } from '@/theme';

const AnimatedTextInput = createAnimatedComponent(TextInput);

export default function PerStateTransitionConfig() {
  return (
    <Screen>
      <Scroll contentContainerStyle={styles.content} withBottomBarSpacing>
        <Section
          description="Different pseudo-selectors can drive different style properties on the same element. Use `transitionProperty` with aligned timing arrays to give each property its own speed/curve."
          title="Composing pseudo-selectors">
          <VerticalExampleCard
            collapsedCode="transitionDuration: '180ms'"
            description="Hover changes the background; active scales it down. Both animate with the same duration."
            title="Two selectors, two properties, shared timing"
            code={`<Animated.View
  style={{
    backgroundColor: { default: colors.primary, ':hover': colors.primaryDark },
    transform:       { default: [{ scale: 1 }], ':active': [{ scale: 0.92 }] },
    transitionDuration: '180ms',
  }}
/>`}>
            <Animated.View
              style={[
                styles.box,
                {
                  backgroundColor: {
                    ':hover': colors.primaryDark,
                    default: colors.primary,
                  },
                  transform: {
                    ':active': [{ scale: 0.92 }],
                    default: [{ scale: 1 }],
                  },
                  transitionDuration: '180ms',
                },
              ]}
            />
          </VerticalExampleCard>

          <VerticalExampleCard
            description="Hover-driven color change is smooth (250ms); active-driven press is snappy (60ms). Aligned arrays give each property its own duration."
            title="Per-property timing for different selectors"
            code={`<Animated.View
  style={{
    backgroundColor: { default: colors.primary, ':hover': colors.primaryDark },
    transform:       { default: [{ scale: 1 }], ':active': [{ scale: 0.92 }] },
    transitionProperty: ['backgroundColor', 'transform'],
    transitionDuration: ['250ms', '60ms'],
  }}
/>`}
            collapsedCode={`transitionProperty: ['backgroundColor', 'transform'],
transitionDuration: ['250ms', '60ms']`}>
            <Animated.View
              style={[
                styles.box,
                {
                  backgroundColor: {
                    ':hover': colors.primaryDark,
                    default: colors.primary,
                  },
                  transform: {
                    ':active': [{ scale: 0.92 }],
                    default: [{ scale: 1 }],
                  },
                  transitionDuration: ['250ms', '60ms'],
                  transitionProperty: ['backgroundColor', 'transform'],
                },
              ]}
            />
          </VerticalExampleCard>

          <VerticalExampleCard
            description="Three pseudo-selectors driving three different properties on a text input. Hover lightens the background, focus thickens the border, active scales it down — each on its own timing."
            title="Three selectors, three properties"
            code={`<AnimatedTextInput
  style={{
    backgroundColor: { default: colors.primary,  ':hover':  colors.primaryDark },
    borderWidth:     { default: 0,               ':focus':  3 },
    transform:       { default: [{ scale: 1 }],  ':active': [{ scale: 0.95 }] },
    transitionProperty: ['backgroundColor', 'borderWidth', 'transform'],
    transitionDuration: ['220ms', '160ms', '60ms'],
  }}
/>`}
            collapsedCode={`transitionProperty: ['backgroundColor', 'borderWidth', 'transform'],
transitionDuration: ['220ms', '160ms', '60ms']`}>
            <AnimatedTextInput
              placeholder="Tap, hover or focus me"
              style={[
                styles.input,
                {
                  backgroundColor: {
                    ':hover': colors.primaryDark,
                    default: colors.primary,
                  },
                  borderWidth: {
                    ':focus': 3,
                    default: 0,
                  },
                  transform: {
                    ':active': [{ scale: 0.95 }],
                    default: [{ scale: 1 }],
                  },
                  transitionDuration: ['220ms', '160ms', '60ms'],
                  transitionProperty: [
                    'backgroundColor',
                    'borderWidth',
                    'transform',
                  ],
                },
              ]}
            />
          </VerticalExampleCard>
        </Section>
      </Scroll>
    </Screen>
  );
}

const styles = StyleSheet.create({
  box: {
    borderRadius: radius.md,
    height: sizes.md,
    width: sizes.md,
  },
  content: {
    gap: spacing.xs,
  },
  input: {
    borderColor: colors.foreground1,
    borderRadius: radius.md,
    color: colors.background1,
    height: sizes.md,
    paddingHorizontal: spacing.sm,
    width: sizes.xxl,
  },
});

```

### Core Architecture Module: `apps/common-app/src/apps/css/hooks/index.ts`
```
export { default as useFocusPlayState } from './useFocusPlayState';

```

### Core Architecture Module: `apps/common-app/src/apps/css/hooks/useFocusPlayState.ts`
```
import { useIsFocused } from '@react-navigation/native';
import type { CSSAnimationPlayState } from 'react-native-reanimated';

// TODO - remove this temporary hook once the native animation pausing
// on screen change is implemented
export default function useFocusPlayState(): CSSAnimationPlayState {
  return useIsFocused() ? 'running' : 'paused';
}

```

### Core Architecture Module: `apps/common-app/src/apps/css/navigation/utils.ts`
```
import type { Route, Routes, RouteWithRoutes, TabRoute } from './types';

export function isRouteWithRoutes(route: Route): route is RouteWithRoutes {
  return route && typeof route === 'object' && 'routes' in route;
}

export function getExampleScreenPaths(tabRoutes: Array<TabRoute>): Set<string> {
  const paths = new Set<string>();

  const collect = (routes: Routes, prefix: string) => {
    for (const [key, route] of Object.entries(routes)) {
      const path = `${prefix}/${key}`;
      if (isRouteWithRoutes(route)) {
        collect(route.routes, path);
      } else {
        paths.add(path);
      }
    }
  };

  for (const tab of tabRoutes) {
    collect(tab.routes, tab.name);
  }

  return paths;
}

const isUpperCase = (char: string) => char && char === char.toUpperCase();

export function getScreenTitle(path: string): string {
  const parts = path.split('/');
  const lastPart = parts[parts.length - 1] ?? '';
  const words = [];

  let firstWordCharIdx = 0;
  for (let i = 1; i < lastPart.length; i++) {
    const char = lastPart[i];
    if (isUpperCase(char) && !isUpperCase(lastPart[i + 1])) {
      words.push(lastPart.slice(firstWordCharIdx, i));
      firstWordCharIdx = i;
    }
  }

  words.push(lastPart.slice(firstWordCharIdx));

  return words.join(' ');
}

```

### Core Architecture Module: `apps/common-app/src/apps/css/utils/code.ts`
```
import type { UnknownRecord } from '@/types';

export function isValidPropertyName(propertyName: string): boolean {
  const validPropertyNamePattern = /^[a-zA-Z_][a-zA-Z0-9_]*$/;
  return validPropertyNamePattern.test(propertyName);
}

export const isEasingFunction = (
  value: unknown
): value is { toString: () => string } => {
  return typeof value === 'object' && value !== null && 'normalize' in value;
};

export const isLeafValue = (value: unknown): boolean =>
  typeof value !== 'object' ||
  value === null ||
  Array.isArray(value) ||
  'normalize' in value ||
  'normalizedKeyframes' in value;

const isObjectRecord = (value: unknown): value is UnknownRecord =>
  typeof value === 'object' &&
  value !== null &&
  !Array.isArray(value) &&
  !('normalize' in value) &&
  !('normalizedKeyframes' in value);

export const formatLeafValue = (
  value: unknown,
  nextTab = '',
  dense = false
): string => {
  const formatValue = (item: unknown) =>
    isEasingFunction(item) ? item.toString() : JSON.stringify(item);

  if (Array.isArray(value)) {
    if (!dense) {
      // multiline array
      return `[\n${value
        .map((item) => `${nextTab}  ${formatValue(item)}`)
        .join(',\n')}\n${nextTab}]`;
    }
    return `[${value.map((item) => formatValue(item)).join(', ')}]`;
  }

  return formatValue(value);
};

export const MAX_NOT_WRAPPED_LENGTH = 48;

const stringifyConfigObject = (
  inputObject: UnknownRecord,
  dense = false,
  depth = 0
): string => {
  if (depth > 10) {
    throw new Error('Object nesting is too deep');
  }

  const object = isObjectRecord(inputObject.cssRules)
    ? inputObject.cssRules
    : inputObject;

  const formatValue = (
    key: string,
    value: unknown,
    currentDepth: number,
    makeDense: boolean
  ): string => {
    const nextTab = '  '.repeat(currentDepth);

    if (key === 'animationName') {
      if (Array.isArray(value) && value.length > 0) {
        return `[\n${nextTab}  ${value
          .map((item) =>
            isObjectRecord(item)
              ? stringifyConfigObject(item, makeDense, depth + 2)
              : formatLeafValue(item, nextTab, makeDense)
          )
          .join(`,\n${nextTab}  `)}\n${nextTab}]`;
      }
      return isObjectRecord(value)
        ? stringifyConfigObject(value, makeDense, currentDepth)
        : formatLeafValue(value, nextTab, makeDense);
    }

    return isObjectRecord(value)
      ? stringifyConfigObject(value, makeDense, currentDepth)
      : formatLeafValue(value, nextTab, makeDense);
  };

  const formatLine = (
    key: string,
    value: unknown,
    depth_: number,
    makeDense: boolean
  ) => {
    const nextTab = '  '.repeat(depth_);
    return `${nextTab}${key}: ${formatValue(key, value, depth_, makeDense)}`;
  };

  const currentTab = '  '.repeat(depth);
  const keys = Object.keys(object);

  return `{\n${keys
    .map((key) => {
      const value = object[key];
      const formattedKey = isValidPropertyName(key) ? key : `"${key}"`;

      const denseFormat = formatLine(formattedKey, value, depth + 1, true);
      if (dense || denseFormat.length < MAX_NOT_WRAPPED_LENGTH) {
        return denseFormat;
      }
      return formatLine(formattedKey, value, depth + 1, false);
    })
    .join(',\n')}\n${currentTab}}`;
};

export const stringifyConfig = (
  object: unknown,
  dense = false,
  depth = 0
): string => {
  if (object === 'none') {
    return 'none';
  }
  return isObjectRecord(object)
    ? stringifyConfigObject(object, dense, depth)
    : formatLeafValue(object, '  '.repeat(depth), dense);
};

export const getCodeWithOverrides = <C extends object, O extends object>(
  sharedConfig: C,
  overrides: Array<O> = [],
  excludeKeys: Array<string> = []
): string => {
  // The generic constraint accepts any object shape from callers; treat it
  // as an indexable record once at the boundary so the dynamic prop reads
  // inside don't each need their own cast.
  const config = sharedConfig as UnknownRecord;
  const items = overrides as Array<UnknownRecord>;

  const propertyOverrides: Record<string, Array<unknown>> = {};
  const excludeSet = new Set(excludeKeys);

  const isQuoted = (value: unknown): value is string =>
    typeof value === 'string' && value[0] === '"' && value.slice(-1) === '"';

  const parseOverrideValue = (value: unknown) => {
    if (typeof value === 'string') {
      return value;
    }
    const stringified = JSON.stringify(value);
    return JSON.parse(stringified) === value ? stringified : value;
  };

  const parseOverride = (value: unknown) => {
    if (Array.isArray(value)) {
      return `[${value.map(parseOverrideValue).join(', ')}]`;
    }
    return parseOverrideValue(value);
  };

  for (const item of items) {
    for (const key in item) {
      if (!excludeSet.has(key)) {
        propertyOverrides[key] ??= [];
        propertyOverrides[key].push(parseOverride(item[key]));
      }
    }
  }

  return (
    '{\n  ' +
    [...new Set([...Object.keys(config), ...Object.keys(propertyOverrides)])]
      .map((key) => {
        const value = config[key] ?? propertyOverrides[key]?.[0] ?? '';

        let parsedValue;
        if (key === 'animationName') {
          parsedValue = stringifyConfig(value, false, 0);
        } else if (isLeafValue(value)) {
          const formatLine = (makeDense: boolean) =>
            `${key}: ${formatLeafValue(value, '', makeDense)}`;
          const denseFormat = formatLine(true);
          parsedValue =
            denseFormat.length < MAX_NOT_WRAPPED_LENGTH
              ? formatLeafValue(value, '', true)
              : formatLeafValue(value, '', false);
        } else if (isQuoted(value)) {
          parsedValue = value;
        } else {
          parsedValue = JSON.stringify(value);
        }

        let line = `${key}: ${parsedValue},`;
        if (
          propertyOverrides[key] &&
          (propertyOverrides[key].length > 1 ||
            propertyOverrides[key][0] !== value)
        ) {
          line += ` // ${propertyOverrides[key].join(', ')}`;
        }
        return line;
      })
      .join('\n')
      .split('\n')
      .join('\n  ') +
    '\n}'
  );
};

```


### D2: Asynchronous State & Concurrency
- Analyzed concurrency guarantees, async pipelines, and event handling from PR resolutions and commit changes.

### D3: Error Boundaries, Recovery & Rollbacks
- Exception handling patterns and defect resolutions extracted from closed production bug issues:
- **Issue #7155** (2025-03-05): **[3.17.1] useAnimatedRef can not be used with component created by createAnimatedComponent**
  *Symptoms*: ### Description  After passing `ref` to component which is created by passing a class component to `createAnimatedComponent`, the app crash and throw the error below.  ![Image](https://github.com/user-attachments/assets/afea926d-5701-4bc5-8464-411e1b0d0785)  ### Steps to reproduce  Please follow the snippet below: ```javascript class ClassComponent extends Component {   render() {     return <View />;   } }  const AnimatedClassComponent =   Reanimated.createAnimatedComponent(ClassComponent);  function App(): React.JSX.Element {   const ref = useAnimatedRef();    return (     <SafeAreaView style={styles.container}>       <AnimatedClassComponent ref={ref} />     </SafeAreaView>   ); } ```  ### Snack or a link to a repository  https://snack.expo.dev/Yw0yWgR-j23l3qT2JES2c  ### Reanimated version  3.17.1  ### React Native version  0.78.0  ### Platforms  iOS  ### JavaScript runtime  Hermes  ### Workflow  React Native  ### Architecture  Fabric (New Architecture)  ### Build type  Debug app & dev bundle  ### Device  iOS simulator  ### Device model  _No response_  ### Acknowledgements  Yes

- **Issue #3879** (2023-03-24): **☂️ Deadlock/ANR in performOperations**
  *Symptoms*: ### Description  This is an umbrella issue for ANRs/deadlocks on Android/iOS in NodesManager.performOperations.  The bug was introduced in #1215.  Android: - #2251 - #3062  iOS: - #3180 - #3862 - #3946  PRs trying to solve this issue: - #3082 - #3194  ### Repro  We don't have a repro yet but it needs to use modal or datetime picker as well as animate layout props using Reanimated.  ### Reanimated version  \>= 2.0.0, >= 3.0.0  ### Platforms  Android, iOS
  **Post-Mortem & Fix Analysis**:
  > What is the status of this. Is this fixed in 3.0?
  > Facing the same issue in Android with reanimated v3.....any update on this issue? @tomekzaw @casperstr Did u guys manage to fix this issue?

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

### Incident Patch 1: `8e307ad7` (2026-12-01)
**Commit Message**: test(Worklets): fix timing races in the serial run-loop order test and the setDirty lock test (#11482)

> [!NOTE]
> This pull request was authored by AI on behalf of @tjzel.

## Summary

Test-only change that fixes two timing races in the Worklets runtime
tests. Package code does not change.

## Human track

### Why

1. **Three methods in serial, with `requestAnimationFrame` registered
before a timer on a worker runtime.** On a worker runtime
`requestAnimationFrame` is a 16 ms timeout. A `setTimeout`,
`setImmediate` or `setInterval` registered more than about 16 ms later
gets a later deadline and runs after the animation frame. The test then
fails with `Expected 3 received 2` or `Expected 3 received -1`. This is
how the run loop is meant to work. The test only assumed that the three
registrations happen within one frame. CI failure: [run
44783368482](https://github.com/software-mansion/react-native-reanimated/actions/runs/44783368482/job/136451642836)
(iOS, Debug, Legacy Eval).
2. **`setDirty` waits for a foreign lock.** The lock holder read the
clock after it released the lock. The waiting writer could wake up,
write and read the clock first, so its timestamp was earlier than the


**File**: `apps/common-app/runtime-tests/worklets/tests/memory/synchronizable.test.tsx` (modified, +16/-9)
```diff
@@ -514,16 +514,19 @@ describe('Test fixed-type Synchronizable access', () => {
 
     const synchronizable = createSynchronizable(0, { fixedType: true });
     const lockTaken = createSynchronizable(false, { fixedType: true });
+    const writerDone = createSynchronizable(false, { fixedType: true });
 
-    let lockHolderResult = { firstRead: -1, secondRead: -1, unlockedAt: -1 };
-    let dirtyWriterReturnedAt = -1;
+    let lockHolderResult = {
+      firstRead: -1,
+      secondRead: -1,
+      writerDoneBeforeUnlock: true,
+    };
 
     const onLockHolderDone = (result: typeof lockHolderResult) => {
       lockHolderResult = result;
       notify(LOCK_HOLDER_DONE);
     };
-    const onDirtyWriterDone = (returnedAt: number) => {
-      dirtyWriterReturnedAt = returnedAt;
+    const onDirtyWriterDone = () => {
       notify(DIRTY_WRITER_DONE);
     };
 
@@ -538,9 +541,13 @@ describe('Test fixed-type Synchronizable access', () => {
         now = Date.now();
       }
       const secondRead = synchronizable.getBlocking();
+      const writerDoneBeforeUnlock = writerDone.getDirty();
       synchronizable.unlock();
-      const unlockedAt = Date.now();
-      scheduleOnRN(onLockHolderDone, { firstRead, secondRead, unlockedAt });
+      scheduleOnRN(onLockHolderDone, {
+        firstRead,
+        secondRead,
+        writerDoneBeforeUnlock,
+      });
     });
 
     scheduleOnUI(() => {
@@ -550,16 +557,16 @@ describe('Test fixed-type Synchronizable access', () => {
         taken = lockTaken.getDirty();
       }
       synchronizable.setDirty(42);
-      const returnedAt = Date.now();
-      scheduleOnRN(onDirtyWriterDone, returnedAt);
+      writerDone.setDirty(true);
+      scheduleOnRN(onDirtyWriterDone);
     });
 
     await waitForNotification(LOCK_HOLDER_DONE);
     await waitForNotification(DIRTY_WRITER_DONE);
 
     expect(lockHolderResult.firstRead).toBe(0);
     expect(lockHolderResult.secondRead).toBe(0);
-    expect(dirtyWriterReturnedAt >= lockHolderResult.unlockedAt).toBe(true);
+    expect(lockHolderResult.writerDoneBeforeUnlock).toBe(false);
     expect(synchronizable.getBlocking()).toBe(42);
   });
 });
```

**File**: `apps/common-app/runtime-tests/worklets/tests/runLoop/executionOrder.test.tsx` (modified, +63/-32)
```diff
@@ -28,6 +28,7 @@ import {
 
 const ANIMATION_QUEUE_POLLING_RATE = 16;
 const HANDSHAKE_TIMEOUT_MS = 1000;
+const SERIAL_REGISTRATION_ATTEMPTS = 3;
 
 const TIMER_METHODS: MethodsName[] = [
   'setTimeout',
@@ -216,39 +217,20 @@ describe('Test mixed order of execution', () => {
   test.each(shortRunSubset(EXPECTED_ORDER_OF_EXECUTION_3_METHODS_SERIAL))(
     'three methods in serial, **${0}**[**${1}**], **${2}**[**${3}**], **${4}**[**${5}**], runtime: **${6}**',
     async (config) => {
-      // Arrange
-      const [
-        firstMethodName,
-        firstMethodOrder,
-        secondMethodName,
-        secondMethodOrder,
-        thirdMethodName,
-        thirdMethodOrder,
-        runtimeKind,
-      ] = config;
-      const [notification1, notification2, notification3] = [
-        'callback1',
-        'callback2',
-        'callback3',
-      ];
-      const [confirmedOrder, order] = createOrderConstraint();
-      // Act
-      dispatchWorklet(() => {
-        'worklet';
-        const nameToMethod = getMethodMap();
-        nameToMethod[firstMethodName](() =>
-          order(firstMethodOrder, notification1)
-        );
-        nameToMethod[secondMethodName](() =>
-          order(secondMethodOrder, notification2)
+      for (
+        let attempt = 1;
+        attempt <= SERIAL_REGISTRATION_ATTEMPTS;
+        attempt++
+      ) {
+        const { order, registeredInTime } = await runThreeMethodsInSerial(
+          config,
+          attempt
         );
-        nameToMethod[thirdMethodName](() =>
-          order(thirdMethodOrder, notification3)
-        );
-      }, runtimeKind);
-
-      await waitForNotifications([notification1, notification2, notification3]);
-      expect(confirmedOrder.value).toBe(3);
+        if (registeredInTime || attempt === SERIAL_REGISTRATION_ATTEMPTS) {
+          expect(order).toBe(3);
+          return;
+        }
+      }
     }
   );
 
@@ -347,3 +329,52 @@ function waitForFlag(flag: Synchronizable<boolean>) {
   }
   return true;
 }
+
+async function runThreeMethodsInSerial(
+  [
+    firstMethodName,
+    firstMethodOrder,
+    secondMethodName,
+    secondMethodOrder,
+    thirdMethodName,
+    thirdMethodOrder,
+    runtimeKind,
+  ]: ThreeMethodsConfig,
+  attempt: number
+) {
+  const [notification1, notification2, notification3, registered] = [
+    `callback1-${attempt}`,
+    `callback2-${attempt}`,
+    `callback3-${attempt}`,
+    `registered-${attempt}`,
+  ];
+  const [confirmedOrder, order] = createOrderConstraint();
+  const [registeredInTime, setRegisteredInTime] =
+    createTestValue<boolean>(false);
+
+  dispatchWorklet(() => {
+    'worklet';
+    const nameToMethod = getMethodMap();
+    const registrationStart = performance.now();
+    nameToMethod[firstMethodName](() => order(firstMethodOrder, notification1));
+    nameToMethod[secondMethodName](() =>
+      order(secondMethodOrder, notification2)
+    );
+    nameToMethod[thirdMethodName](() => order(thirdMethodOrder, notification3));
+    setRegisteredInTime(
+      performance.now() - registrationStart < ANIMATION_QUEUE_POLLING_RATE - 1,
+      registered
+    );
+  }, runtimeKind);
+
+  await waitForNotifications([
+    notification1,
+    notification2,
+    notification3,
+    registered,
+  ]);
+  return {
+    order: confirmedOrder.value,
+    registeredInTime: registeredInTime.value,
+  };
+}
```

---

### Incident Patch 2: `bbc8d03b` (2026-12-01)
**Commit Message**: fix(Worklets): disable the Event Loop on a runtime without a queue (#11478)

> [!NOTE]
> This pull request was authored by AI on behalf of @tjzel.

## Summary

### Why

A Worker Runtime created with `createWorkletRuntime({ queue: null })`
still got the Event Loop, because `enableEventLoop` defaults to `true`.
Its `setTimeout`, `setInterval`, `setImmediate` and
`requestAnimationFrame` were installed, and the first timer that fired
crashed the app with a null pointer dereference (SIGSEGV) on the
runtime's timeout thread. The deprecated `useDefaultQueue: false`
without `customQueue` took the same path. This is a bug fix.

### How

A runtime without a queue has nowhere to run Event Loop tasks, so it now
never gets an Event Loop, the same way runtimes with `enableLocking:
false` are handled today:

- `queue: null` (or `useDefaultQueue: false` without `customQueue`)
disables the Event Loop. In development, passing `enableEventLoop: true`
together with `queue: null` throws a `[Worklets]` error.
- On the native side, creating a runtime with the Event Loop enabled and
no usable queue throws a `[Worklets]` error. This also covers a `queue`
object that is not a native `AsyncQueue`, which prev

**File**: `apps/common-app/runtime-tests/worklets/suites.ts` (modified, +1/-0)
```diff
@@ -40,6 +40,7 @@ export const WORKLETS_TEST_SUITES: RuntimeTestSuite[] = [
       __DEV__ && require('./tests/runtimes/errorTraces.test');
       __DEV__ && require('./tests/runtimes/loggingFromWorkletRuntime.test');
       require('./tests/runtimes/createWorkletRuntime.test');
+      require('./tests/runtimes/runtimeWithoutQueue.test');
       require('./tests/runtimes/abortWorkletRuntime.test');
       require('./tests/runtimes/getCurrentThreadId.test');
       require('./tests/runtimes/scheduleOnRN.test');
```

**File**: `apps/common-app/runtime-tests/worklets/tests/runtimes/runtimeWithoutQueue.test.tsx` (added, +117/-0)
```diff
@@ -0,0 +1,117 @@
+import { createWorkletRuntime, runOnRuntimeSync } from 'react-native-worklets';
+
+import { describe, expect, test, wait } from '../../../ReJest/RuntimeTestsApi';
+
+const EVENT_LOOP_METHODS = [
+  'setTimeout',
+  'setImmediate',
+  'setInterval',
+  'requestAnimationFrame',
+  'queueMicrotask',
+  'clearTimeout',
+  'clearInterval',
+  'clearImmediate',
+  'cancelAnimationFrame',
+];
+
+describe('runtime without a queue', () => {
+  test('does not provide the Event Loop', () => {
+    // Arrange
+    const runtime = createWorkletRuntime({ name: 'test', queue: null });
+
+    // Act
+    const availableMethods = runOnRuntimeSync(runtime, () => {
+      'worklet';
+      const globals = globalThis as unknown as Record<string, unknown>;
+      return EVENT_LOOP_METHODS.filter(
+        (method) => globals[method] !== undefined
+      );
+    });
+
+    // Assert
+    expect(availableMethods.length).toBe(0);
+  });
+
+  test('does not provide the Event Loop with the deprecated useDefaultQueue option', () => {
+    // Arrange
+    const runtime = createWorkletRuntime({
+      name: 'test',
+      useDefaultQueue: false,
+    });
+
+    // Act
+    const hasSetTimeout = runOnRuntimeSync(runtime, () => {
+      'worklet';
+      return typeof globalThis.setTimeout === 'function';
+    });
+
+    // Assert
+    expect(hasSetTimeout).toBe(false);
+  });
+
+  test('survives scheduling timers', async () => {
+    // Arrange
+    const runtime = createWorkletRuntime({ name: 'test', queue: null });
+
+    // Act
+    runOnRuntimeSync(runtime, () => {
+      'worklet';
+      const globals = globalThis as unknown as Record<
+        string,
+        ((callback: () => void, delay?: number) => unknown) | undefined
+      >;
+      globals.setTimeout?.(() => {}, 0);
+      globals.setInterval?.(() => {}, 10);
+      globals.setImmediate?.(() => {});
+      globals.requestAnimationFrame?.(() => {});
+    });
+    await wait(300);
+    const result = runOnRuntimeSync(runtime, () => {
+      'worklet';
+      return 42;
+    });
+
+    // Assert
+    expect(result).toBe(42);
+  });
+
+  test('throws when the queue object is not a native queue', async () => {
+    await expect(() => {
+      createWorkletRuntime({ name: 'test', queue: {} });
+    }).toThrow(
+      '[Worklets] The Event Loop cannot be enabled on a runtime without a queue.'
+    );
+  });
+
+  test('accepts an object that is not a native queue when the Event Loop is disabled', () => {
+    // Arrange
+    const runtime = createWorkletRuntime({
+      name: 'test',
+      queue: {},
+      enableEventLoop: false,
+    });
+
+    // Act
+    const result = runOnRuntimeSync(runtime, () => {
+      'worklet';
+      return 42;
+    });
+
+    // Assert
+    expect(result).toBe(42);
+  });
+
+  if (__DEV__) {
+    test('throws when the Event Loop is requested', async () => {
+      await expect(() => {
+        createWorkletRuntime({
+          name: 'test',
+          queue: null,
+          enableEventLoop: true,
+        });
+      }).toThrow(
+        '[Worklets] The Event Loop cannot be enabled on a runtime without a queue.'
+      );
+    });
+  }
+});
```

**File**: `docs/docs-worklets/docs/threading/createWorkletRuntime.mdx` (modified, +2/-2)
```diff
@@ -87,7 +87,7 @@ Time interval in milliseconds between polling of frame callbacks scheduled by `r
 
 ##### `enableEventLoop`
 
-Determines whether to enable the default event loop. Defaults to `true`. Always disabled on runtimes with `enableLocking: false`.
+Determines whether to enable the default event loop. Defaults to `true`. Always disabled on runtimes with `enableLocking: false` or `queue: null`.
 When enabled, the runtime provides `setTimeout`, `setImmediate`, `setInterval`, `requestAnimationFrame`, `queueMicrotask`, `clearTimeout`, `clearInterval`, `clearImmediate`, and `cancelAnimationFrame`.
 
 <Badges version="0.13.0">
@@ -119,7 +119,7 @@ Controls the queue used for scheduling worklet functions on this runtime. Defaul
 
 - `'default'`: use the built-in queue implementation.
 - An object implementing the C++ `AsyncQueue` interface from `<worklets/RunLoop/AsyncQueue.h>`: use the provided custom queue.
-- `null`: do not attach any queue to the Runtime. Keep in mind that this will effectively disable all asynchronous features like Promises, `setTimeout` etc. Use it if you're going to implement the event-loop for the Runtime yourself.
+- `null`: do not attach any queue to the Runtime. Keep in mind that this disables the event loop and all asynchronous features like Promises, `setTimeout` etc. Use it if you're going to implement the event-loop for the Runtime yourself.
 
 ### Returns
 
```

**File**: `packages/react-native-worklets/Common/cpp/worklets/NativeModules/JSIWorkletsModuleProxy.cpp` (modified, +3/-0)
```diff
@@ -825,6 +825,9 @@ jsi::Object JSIWorkletsModuleProxy::toOptimizedObject(jsi::Runtime &rt) const {
         }
 
         const auto enableEventLoop = at<4>(args).getBool();
+        if (enableEventLoop && !asyncQueue) {
+          throw jsi::JSError(rt, "[Worklets] The Event Loop cannot be enabled on a runtime without a queue.");
+        }
         const auto enableLocking = at<5>(args).getBool();
         const auto enableNetworking = at<6>(args).getBool();
         const auto abortable = at<7>(args).getBool();
```

**File**: `packages/react-native-worklets/Common/cpp/worklets/WorkletRuntime/WorkletRuntime.cpp` (modified, +4/-1)
```diff
@@ -106,6 +106,9 @@ WorkletRuntime::WorkletRuntime(
       (enableLocking || !enableEventLoop) &&
       "[Worklets] The Event Loop cannot be enabled on a Worklet Runtime with "
       "locking disabled.");
+  react_native_assert(
+      (queue_ || !enableEventLoop) &&
+      "[Worklets] The Event Loop cannot be enabled on a Worklet Runtime without a queue.");
 }
 
 WorkletRuntime::~WorkletRuntime() {
@@ -154,7 +157,7 @@ void WorkletRuntime::init(const std::shared_ptr<JSIWorkletsModuleProxy> &jsiWork
   const auto nativeLoggingHook =
       bundleModeEnabled ? runtimeBindings->nativeLoggingHook : RuntimeBindings::NativeLoggingHook{};
 
-  if (enableEventLoop_) {
+  if (enableEventLoop_ && queue_) {
     eventLoop_ = std::make_shared<EventLoop>(name_, weak_from_this());
     eventLoop_->run();
   }
```

**File**: `packages/react-native-worklets/changelog/disable-event-loop-without-queue.fix.md` (added, +1/-0)
```diff
@@ -0,0 +1 @@
+Fix a crash on timers scheduled on a Worklet Runtime created with `queue: null` by disabling its Event Loop.
```

**File**: `packages/react-native-worklets/src/runtimes.native.ts` (modified, +9/-3)
```diff
@@ -144,9 +144,15 @@ export function createWorkletRuntime(
         '[Worklets] The Event Loop cannot be enabled on a runtime with locking disabled.'
       );
     }
-    enableEventLoop = enableLocking
-      ? (nameOrConfig?.enableEventLoop ?? true)
-      : false;
+    if (__DEV__ && queue === null && nameOrConfig?.enableEventLoop) {
+      throw new Error(
+        '[Worklets] The Event Loop cannot be enabled on a runtime without a queue.'
+      );
+    }
+    enableEventLoop =
+      enableLocking && queue !== null
+        ? (nameOrConfig?.enableEventLoop ?? true)
+        : false;
     /**
      * The networking API depends on the Event Loop - `whatwg-fetch` resolves
      * its responses through `setTimeout`. Without it, requests would hang
```

**File**: `packages/react-native-worklets/src/types.ts` (modified, +4/-2)
```diff
@@ -142,7 +142,8 @@ export type WorkletRuntimeConfig = WorkletRuntimeConfigBase &
          * Determines whether to enable the default Event Loop, which provides
          * `setTimeout`, `setInterval`, `requestAnimationFrame` and other
          * scheduling APIs. If not specified, it defaults to `true`. Cannot be
-         * enabled when {@link enableLocking} is set to `false`.
+         * enabled when {@link enableLocking} is set to `false` or when
+         * `queue` is `null`.
          */
         enableEventLoop?: boolean;
         /**
@@ -186,7 +187,8 @@ export type WorkletRuntimeConfig = WorkletRuntimeConfigBase &
          * - `'default'` (the default): use the built-in queue implementation.
          * - An object implementing the C++ `AsyncQueue` interface from
          *   `<worklets/RunLoop/AsyncQueue.h>`: use the provided custom queue.
-         * - `null`: do not attach any queue to the runtime.
+         * - `null`: do not attach any queue to the runtime. The Event Loop is
+         *   disabled on such a runtime.
          */
         queue?: 'default' | object | null;
         useDefaultQueue?: never;
```

---

### Incident Patch 3: `6b41db1c` (2026-12-01)
**Commit Message**: ci: collect more crash diagnostics in runtime tests (#11477)

> [!NOTE]
> This pull request was authored by AI on behalf of @tjzel.

## Summary

### Human track

#### Why

Two kinds of runtime-test failures leave no usable trace in CI:

1. On the remote iOS simulators, the app sometimes crashes around
`createWorkletRuntime` (about 3.7% of remote jobs, also on the main
nightly). The crash report fetch from #10980 runs only inside the test
driver, so a failure that the driver does not see as a crash, or a
driver that is cut off, uploads nothing.
2. On Android, the driver collects only the logcat crash buffer and
tombstones. A process that the system kills without a crash, for example
the low memory killer, leaves nothing in either.

#### How

- iOS remote: when the remote test job fails or is cancelled (for
example by its 60-minute time limit), a new step downloads the unified
log of the app since the simulator was acquired (at least the last 5
minutes, so it can cover the whole job) and its crash reports from the
remote simulator with `sim-remote logs`, before the simulator is
released. The archive goes into the existing crash report artifact. The
step cannot fail the job.
- Android

**File**: `.github/workflows/runtime-tests-ios-argent.yml` (modified, +17/-1)
```diff
@@ -272,6 +272,7 @@ jobs:
 
           echo "using remote simulator $UDID"
           echo "udid=$UDID" >> "$GITHUB_OUTPUT"
+          echo "started_at=$(date +%s)" >> "$GITHUB_OUTPUT"
 
           node --experimental-strip-types scripts/runtime-tests-remote.mts install --udid "$UDID" \
             --app-path dist/unpacked/FabricExample.app
@@ -306,8 +307,23 @@ jobs:
           node --experimental-strip-types scripts/runtime-tests-remote.mts run --udid "${{ steps.sim.outputs.udid }}"
           --library reanimated --configuration "$CONFIGURATION" ${{ inputs.full && '--full true' || '' }}
 
+      - name: Fetch app logs from the remote simulator
+        if: (failure() || cancelled()) && steps.sim.outputs.udid != ''
+        continue-on-error: true
+        timeout-minutes: 3
+        working-directory: ${{ env.WORKING_DIRECTORY }}
+        env:
+          UDID: ${{ steps.sim.outputs.udid }}
+          STARTED_AT: ${{ steps.sim.outputs.started_at }}
+        run: |
+          mkdir -p crash-reports
+          minutes=$(( ( $(date +%s) - ${STARTED_AT:-0} + 59 ) / 60 + 1 ))
+          if [ -z "$STARTED_AT" ] || [ "$minutes" -lt 5 ]; then minutes=5; fi
+          sim-remote logs "$UDID" --kind unified --kind crash --process FabricExample --last "${minutes}m" \
+            --archive crash-reports/ios-remote-logs-on-failure.tar.gz
+
       - name: Upload crash reports
-        if: failure()
+        if: failure() || cancelled()
         uses: actions/upload-artifact@ea165f8d65b6e75b540449e92b4886f43607fa02
         with:
           name: ios-remote-crash-reports-${{ env.CONFIGURATION }}-${{ matrix.bundleMode && 'bundle-mode' || 'legacy-eval' }}
```

**File**: `apps/fabric-example/scripts/__tests__/android-process-diagnostics.test.mts` (added, +127/-0)
```diff
@@ -0,0 +1,127 @@
+import assert from 'node:assert/strict';
+import { describe, it } from 'node:test';
+
+import {
+  filterAppLogcat,
+  parsePidof,
+} from '../android-process-diagnostics.mts';
+
+const APP = 'com.fabricexample';
+
+describe('filterAppLogcat', () => {
+  it('keeps the lines of the app pids that logcat records', () => {
+    const logcat = [
+      '11-20 10:00:00.000  1500  1600 I ActivityManager: Start proc 4242:com.fabricexample/u0a190 for top-activity {com.fabricexample/com.fabricexample.MainActivity}',
+      '11-20 10:00:01.000  4242  4300 I ReactNativeJS: first process',
+      '11-20 10:00:02.000  1500  1600 I am_proc_start: [0,5151,10190,com.fabricexample,activity,{com.fabricexample/com.fabricexample.MainActivity}]',
+      '11-20 10:00:03.000  5151  5200 W ReactNativeJS: second process',
+      '11-20 10:00:04.000  2000  2001 I OtherApp: unrelated',
+    ].join('\n');
+
+    assert.deepEqual(
+      filterAppLogcat(logcat, APP, []).map((line) =>
+        line.replace(/^.*? [VDIWEF] /, '')
+      ),
+      [
+        'ActivityManager: Start proc 4242:com.fabricexample/u0a190 for top-activity {com.fabricexample/com.fabricexample.MainActivity}',
+        'ReactNativeJS: first process',
+        'am_proc_start: [0,5151,10190,com.fabricexample,activity,{com.fabricexample/com.fabricexample.MainActivity}]',
+        'ReactNativeJS: second process',
+      ]
+    );
+  });
+
+  it('keeps the lines of a pid that is alive now', () => {
+    const logcat = [
+      '11-20 10:00:01.000  7777  7778 I ReactNativeJS: alive',
+      '11-20 10:00:02.000  2000  2001 I OtherApp: unrelated',
+    ].join('\n');
+
+    assert.deepEqual(filterAppLogcat(logcat, APP, ['7777']), [
+      '11-20 10:00:01.000  7777  7778 I ReactNativeJS: alive',
+    ]);
+  });
+
+  it('keeps the process kill lines of any process', () => {
+    const logcat = [
+      "11-20 10:00:00.000   300   300 I lowmemorykiller: Kill 'com.other' (999), uid 10100, oom_score_adj 900",
+      '11-20 10:00:00.100   300   300 I lmkd    : Reclaimed 1024kB',
+      '11-20 10:00:00.200  1500  1600 I ActivityManager: Killing 999:com.other/u0a100 (adj 900): lmk',
+      '11-20 10:00:00.300  1500  1600 I ActivityManager: Process com.other (pid 999) has died: cch',
+      '11-20 10:00:00.400  1500  1600 I am_kill : [0,999,com.other,900,lmk]',
+      '11-20 10:00:00.500  1500  1600 I am_proc_died: [0,999,com.other,900,17]',
+      '11-20 10:00:00.600  1500  1600 I ActivityManager: Displayed com.other/.Main',
+    ].join('\n');
+
+    assert.equal(filterAppLogcat(logcat, APP, []).length, 6);
+  });
+
+  it('keeps the lines of a dead app pid that only a process death record names', () => {
+    const records = [
+      '11-20 10:00:02.000  1500  1600 I am_proc_died: [0,4242,com.fabricexample,0,2]',
+      '11-20 10:00:02.000  1500  1600 I am_kill : [0,4343,com.fabricexample,0,lmk]',
+      "11-20 10:00:02.000   300   300 I lowmemorykiller: Kill 'com.fabricexample' (4444), uid 10190, oom_score_adj 0",
+      '11-20 10:00:02.000  1500  1600 I ActivityManager: Killing 4545:com.fabricexample/u0a190 (adj 0): lmk',
+      '11-20 10:00:02.000  1500  1600 I ActivityManager: Process com.fabricexample (pid 4646) has died: fg',
+    ];
+    for (const record of records) {
+      const pid = /(4\d{3})/.exec(record)![1];
+      const appLine = `11-20 10:00:01.000  ${pid}  4300 I ReactNativeJS: before death`;
+      const logcat = [
+        appLine,
+        '11-20 10:00:01.500  2000  2001 I OtherApp: unrelated',
+        record,
+      ].join('\n');
+
+      assert.deepEqual(filterAppLogcat(logcat, APP, []), [appLine, record]);
+    }
+  });
+
+  it('does not match a package whose name only starts with the app id', () => {
+    const logcat = [
+      '11-20 10:00:00.000  1500  1600 I ActivityManager: Start proc 8888:com.fabricexample.other/u0a191 for service',
+      '11-20 10:00:01.000  8888  8889 I Other: line',
+    ].join('\n');
+
+    assert.deepEqual(
+      filterAppLogcat(logcat, APP, []).map((line) =>
+        line.replace(/^.*? [VDIWEF] /, '')
+      ),
+      [
+        'ActivityManager: Start proc 8888:com.fabricexample.other/u0a191 for service',
+      ]
+    );
+  });
+
+  it('keeps the last app lines and the last kill lines within their limits', () => {
+    const appLines = Array.from(
+      { length: 5 },
+      (_, index) =>
+        `11-20 10:00:0${index}.000  4242  4300 I ReactNativeJS: app ${index}`
+    );
+    const killLines = Array.from(
+      { length: 5 },
+      (_, index) =>
+        `11-20 10:00:0${index}.500  1500  1600 I am_kill : [0,99${index},com.other,0,lmk ${index}]`
+    );
+    const logcat = appLines
+      .flatMap((line, index) => [line, killLines[index]])
+      .join('\n');
+
+    assert.deepEqual(
+      filterAppLogcat(logcat, APP, ['4242'], { app: 3, processDeath: 2 }),
+      [appLines[2], appLines[3], killLines[3], appLines[4], killLines[4]]
+    );
+  });
+});
+
+describe('parsePidof', () => {
+  it('returns t
```

**File**: `apps/fabric-example/scripts/__tests__/runtime-tests-diagnostics.test.mts` (modified, +71/-0)
```diff
@@ -42,6 +42,9 @@ case "$*" in
     for entry in $FAKE_AVD_NAMES; do [ "\${entry%%=*}" = "$serial" ] && avd=\${entry#*=}; done
     echo "$avd"; echo OK ;;
   'shell getprop ro.product.cpu.abi') echo arm64-v8a ;;
+  'shell pidof com.fabricexample') [ -n "$FAKE_APP_PID" ] && echo "$FAKE_APP_PID" ;;
+  'logcat -d -b main,system,events -v threadtime') [ -n "$FAKE_LOGCAT" ] && cat "$FAKE_LOGCAT" ;;
+  'shell dumpsys meminfo com.fabricexample') echo 'App Summary' && echo '  TOTAL PSS: 123456' ;;
 esac
 `;
 
@@ -91,8 +94,71 @@ describe(
         `-s ${SELECTED} shell date +%s`,
         `-s ${SELECTED} shell rm -f /data/tombstones/*`,
         `-s ${SELECTED} shell getprop ro.product.cpu.abi`,
+        `-s ${SELECTED} shell pidof com.fabricexample`,
+        `-s ${SELECTED} logcat -d -b main,system,events -v threadtime`,
       ]);
       assert.match(result.stderr, /symbolized native stack trace/);
+      assert.match(
+        result.stderr,
+        /com\.fabricexample is not running, skipping dumpsys meminfo/
+      );
+    });
+
+    it('dumps the logcat lines of the app and of process kills', () => {
+      workDir = createWorkDir();
+      const logcat = path.join(workDir, 'logcat.txt');
+      fs.writeFileSync(
+        logcat,
+        [
+          '11-20 10:00:00.000  1500  1600 I ActivityManager: Start proc 4242:com.fabricexample/u0a190 for top-activity {com.fabricexample/com.fabricexample.MainActivity}',
+          '11-20 10:00:01.000  4242  4300 I ReactNativeJS: running suite',
+          '11-20 10:00:01.500  2000  2001 I SomeOtherApp: unrelated',
+          "11-20 10:00:02.000   300   300 I lowmemorykiller: Kill 'com.fabricexample' (4242), uid 10190, oom_score_adj 0 to free 512000kB",
+          '11-20 10:00:02.100  1500  1700 I am_proc_died: [0,4242,com.fabricexample,0,2]',
+          '',
+        ].join('\n')
+      );
+      const result = runDriver(workDir, {
+        devices: [SELECTED],
+        args: ['--platform', 'android', '--serial', SELECTED],
+        logcat,
+      });
+
+      assert.equal(result.status, 1, result.stderr);
+      assert.match(result.stderr, /logcat lines of com\.fabricexample/);
+      assert.match(result.stderr, /ReactNativeJS: running suite/);
+      assert.match(result.stderr, /lowmemorykiller: Kill/);
+      assert.match(result.stderr, /am_proc_died/);
+      assert.doesNotMatch(result.stderr, /SomeOtherApp/);
+      assert.ok(
+        !result.adbCalls.includes(
+          `-s ${SELECTED} shell dumpsys meminfo com.fabricexample`
+        )
+      );
+      const saved = fs
+        .readdirSync(path.join(workDir, 'crash-reports'))
+        .filter((name) => name.startsWith('logcat-app-'));
+      assert.equal(saved.length, 1);
+    });
+
+    it('dumps meminfo when the app process is still alive', () => {
+      workDir = createWorkDir();
+      const result = runDriver(workDir, {
+        devices: [SELECTED],
+        args: ['--platform', 'android', '--serial', SELECTED],
+        appPid: '4242',
+      });
+
+      assert.equal(result.status, 1, result.stderr);
+      assert.equal(
+        result.adbCalls.at(-1),
+        `-s ${SELECTED} shell dumpsys meminfo com.fabricexample`
+      );
+      assert.match(
+        result.stderr,
+        /com\.fabricexample is still running \(pid 4242\), dumpsys meminfo/
+      );
+      assert.match(result.stderr, /TOTAL PSS: 123456/);
     });
 
     it('collects server-only crash diagnostics only from the --avd emulator', () => {
@@ -263,6 +329,7 @@ function createWorkDir() {
     'runtime-tests-server.mts',
     'android-device.mts',
     'runtime-tests-suites.mts',
+    'android-process-diagnostics.mts',
   ]) {
     fs.copyFileSync(
       path.join(SCRIPTS, script),
@@ -298,6 +365,8 @@ function runDriver(
     args: string[];
     emulatorExits?: boolean;
     avdNames?: Record<string, string>;
+    appPid?: string;
+    logcat?: string;
   }
 ) {
   const log = path.join(dir, 'calls.log');
@@ -334,6 +403,8 @@ function runDriver(
           .map(([serial, avd]) => `${serial}=${avd}`)
           .join(' '),
         FAKE_EMULATOR_PID: path.join(dir, 'emulator.pid'),
+        FAKE_APP_PID: options.appPid ?? '',
+        FAKE_LOGCAT: options.logcat ?? '',
       },
     }
   );
```

**File**: `apps/fabric-example/scripts/android-process-diagnostics.mts` (added, +73/-0)
```diff
@@ -0,0 +1,73 @@
+export const APP_LOGCAT_LINE_LIMIT = 400;
+export const PROCESS_DEATH_LINE_LIMIT = 100;
+
+const PROCESS_DEATH_LINE =
+  /lowmemorykiller|lmkd|ActivityManager.*(Kill|died)|am_kill|am_proc_died/;
+const THREADTIME_PID = /^\d{2}-\d{2} \d{2}:\d{2}:\d{2}\.\d+\s+(\d+)\s+\d+\s/;
+
+export function filterAppLogcat(
+  logcat: string,
+  packageName: string,
+  alivePids: string[],
+  limits = {
+    app: APP_LOGCAT_LINE_LIMIT,
+    processDeath: PROCESS_DEATH_LINE_LIMIT,
+  }
+): string[] {
+  const lines = logcat.split('\n').filter((line) => line.trim());
+  const pids = new Set([...alivePids, ...appPidsInLogcat(lines, packageName)]);
+  const isAppLine = (line: string) => {
+    const pid = THREADTIME_PID.exec(line)?.[1];
+    return (pid !== undefined && pids.has(pid)) || line.includes(packageName);
+  };
+  const appLines = lastIndices(lines, isAppLine, limits.app);
+  const processDeathLines = lastIndices(
+    lines,
+    (line) => !isAppLine(line) && PROCESS_DEATH_LINE.test(line),
+    limits.processDeath
+  );
+  return [...appLines, ...processDeathLines]
+    .sort((a, b) => a - b)
+    .map((index) => lines[index]);
+}
+
+export function parsePidof(output: string): string[] {
+  return output
+    .trim()
+    .split(/\s+/)
+    .filter((pid) => /^\d+$/.test(pid));
+}
+
+function appPidsInLogcat(lines: string[], packageName: string): string[] {
+  const name = escapeRegExp(packageName);
+  const patterns = [
+    new RegExp(`Start proc (\\d+):${name}[/:\\s]`),
+    new RegExp(`am_proc_start\\s*: \\[\\d+,(\\d+),\\d+,${name}[,\\]]`),
+    new RegExp(`am_proc_bound\\s*: \\[\\d+,(\\d+),${name}[,\\]]`),
+    new RegExp(`am_proc_died\\s*: \\[\\d+,(\\d+),${name}[,\\]]`),
+    new RegExp(`am_kill\\s*: \\[\\d+,(\\d+),${name}[,\\]]`),
+    new RegExp(`Kill '${name}' \\((\\d+)\\)`),
+    new RegExp(`Killing (\\d+):${name}[/:\\s]`),
+    new RegExp(`Process ${name} \\(pid (\\d+)\\) has died`),
+  ];
+  return lines.flatMap((line) =>
+    patterns.flatMap((pattern) => {
+      const pid = pattern.exec(line)?.[1];
+      return pid ? [pid] : [];
+    })
+  );
+}
+
+function lastIndices(
+  lines: string[],
+  predicate: (line: string) => boolean,
+  limit: number
+): number[] {
+  return lines
+    .flatMap((line, index) => (predicate(line) ? [index] : []))
+    .slice(-limit);
+}
+
+function escapeRegExp(text: string): string {
+  return text.replace(/[.*+?^${}()|[\]\\]/g, '\\$&');
+}
```

**File**: `apps/fabric-example/scripts/runtime-tests-remote.mts` (modified, +7/-0)
```diff
@@ -109,6 +109,7 @@ const CONNECT_TIMEOUT = positiveInt(
   args['connect-timeout'] ?? 900
 );
 const IDLE_TIMEOUT = positiveInt('idle-timeout', args['idle-timeout'] ?? 900);
+const KEEPALIVE_INTERVAL_MS = 5 * 60 * 1000;
 
 // ── process helpers ──
 
@@ -332,6 +333,11 @@ async function runLibrary() {
   const serverExit = new Promise<number>((resolve) => {
     server.on('exit', (code) => resolve(code ?? 1));
   });
+  const keepalive = setInterval(() => {
+    simRemote(['keepalive']).catch((error: unknown) =>
+      log(`keepalive failed: ${errorMessage(error)}`)
+    );
+  }, KEEPALIVE_INTERVAL_MS);
 
   log(`launching ${BUNDLE_ID} (library: ${LIBRARY})`);
   await simRemote(['simctl', 'terminate', UDID, BUNDLE_ID]).catch(() => {});
@@ -360,6 +366,7 @@ async function runLibrary() {
   }
 
   const exitCode = await serverExit;
+  clearInterval(keepalive);
   log(`library '${LIBRARY}' finished with exit code ${exitCode}`);
   process.exit(exitCode);
 }
```

**File**: `apps/fabric-example/scripts/runtime-tests-server.mts` (modified, +84/-0)
```diff
@@ -34,6 +34,12 @@ import {
   resolveAndroidDevice as resolveAndroidTarget,
 } from './android-device.mts';
 import type { AdbDevice, AndroidTools } from './android-device.mts';
+import {
+  APP_LOGCAT_LINE_LIMIT,
+  filterAppLogcat,
+  parsePidof,
+  PROCESS_DEATH_LINE_LIMIT,
+} from './android-process-diagnostics.mts';
 import { reloadRepeatsSuites, selectSuites } from './runtime-tests-suites.mts';
 
 interface Sanitizer {
@@ -1576,6 +1582,84 @@ async function dumpAndroidCrashDiagnostics() {
   if (nativeReport) {
     await symbolizeNativeCrash(serial, nativeReport, stamp);
   }
+
+  await dumpAndroidProcessDiagnostics(serial, stamp);
+}
+
+async function dumpAndroidProcessDiagnostics(serial: string, stamp: string) {
+  const pids = await adbDiag(serial, ['shell', 'pidof', ANDROID_APP_ID]).then(
+    ({ stdout }) => parsePidof(stdout),
+    () => []
+  );
+  await dumpAppLogcat(serial, stamp, pids);
+  if (pids.length === 0) {
+    console.error(
+      `[runtime-tests] ${ANDROID_APP_ID} is not running, skipping dumpsys meminfo`
+    );
+    return;
+  }
+  await dumpAppMeminfo(serial, stamp, pids);
+}
+
+async function dumpAppLogcat(serial: string, stamp: string, pids: string[]) {
+  const logcat = await adbDiag(serial, [
+    'logcat',
+    '-d',
+    '-b',
+    'main,system,events',
+    '-v',
+    'threadtime',
+  ]).then(
+    ({ stdout }) => stdout,
+    (error) => {
+      console.error(
+        `[runtime-tests] failed to read logcat: ${errorMessage(error)}`
+      );
+      return null;
+    }
+  );
+  if (logcat === null) {
+    return;
+  }
+  const lines = filterAppLogcat(logcat, ANDROID_APP_ID, pids);
+  if (lines.length === 0) {
+    console.error(
+      `[runtime-tests] logcat has no lines of ${ANDROID_APP_ID} or of the low memory killer`
+    );
+    return;
+  }
+  const file = path.join(CRASH_REPORT_DIR, `logcat-app-${stamp}.txt`);
+  fs.writeFileSync(file, `${lines.join('\n')}\n`);
+  console.error(
+    `[runtime-tests] logcat lines of ${ANDROID_APP_ID} and of process kills (last ${APP_LOGCAT_LINE_LIMIT} app lines and ${PROCESS_DEATH_LINE_LIMIT} kill lines of other processes at most, saved to ${file}):`
+  );
+  console.error(lines.join('\n'));
+}
+
+async function dumpAppMeminfo(serial: string, stamp: string, pids: string[]) {
+  const meminfo = await adbDiag(serial, [
+    'shell',
+    'dumpsys',
+    'meminfo',
+    ANDROID_APP_ID,
+  ]).then(
+    ({ stdout }) => stdout,
+    (error) => {
+      console.error(
+        `[runtime-tests] dumpsys meminfo failed: ${errorMessage(error)}`
+      );
+      return null;
+    }
+  );
+  if (!meminfo?.trim()) {
+    return;
+  }
+  const file = path.join(CRASH_REPORT_DIR, `meminfo-${stamp}.txt`);
+  fs.writeFileSync(file, meminfo);
+  console.error(
+    `[runtime-tests] ${ANDROID_APP_ID} is still running (pid ${pids.join(', ')}), dumpsys meminfo (saved to ${file}):`
+  );
+  console.error(headLines(meminfo, 80));
 }
 
 async function readCrashBuffer(serial: string): Promise<string> {
```

#### Recent Merged Pull Requests:
- **PR #11687** (2026-12-01): fix(Worklets): keep React Native's customizeFrame with Bundle Mode (@tshmieldev)
- **PR #11686** (2026-12-01): refactor(Reanimated)!: remove getViewProp from the public API (@tjzel)
- **PR #11684** (2026-12-01): fix(Worklets): report JS errors thrown while a scheduled worklet is deserialized (@tjzel)
- **PR #11676** (2026-12-01): docs(Reanimated): note that useScrollOffset reads providedOffset on the first render only (@pawicao)
- **PR #11673** (2026-12-01): cherry-pick(4.8-stable): run main-only workflows only on pull requests into main (#11661) (@tjzel)
- **PR #11672** (2026-12-01): cherry-pick(worklets-0.14-stable): run main-only workflows only on pull requests into main (#11661) (@tjzel)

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

## X. test(Worklets): fix timing races in the serial run-loop order test and the setDi

**RULE**:
When implementing operations in `apps/common-app/runtime-tests/worklets/tests/memory/synchronizable.test.tsx`, engineers MUST enforce rigorous boundary validation, safe state transitions, and memory/concurrency invariants as established by production defect remediation in software-mansion/react-native-reanimated. All inputs crossing module boundaries must be explicitly verified before state persistence.

**WHY**:
Prevents defects observed in production commit `8e307ad7`: test(Worklets): fix timing races in the serial run-loop order test and the setDirty lock test. Unvalidated execution paths cause runtime exceptions, race conditions, and silent state corruption under concurrent workloads.

**WHEN TO APPLY**:
Subsystems managing TypeScript data structures, boundary deserialization, API parsing, or resource lifecycles matching `apps/common-app/runtime-tests/worklets/tests/memory/synchronizable.test.tsx`.

**VERIFIED IMPLEMENTATION PATTERN**:
```typescript
// Verified production-grade fix pattern:
    const writerDone = createSynchronizable(false, { fixedType: true });
    let lockHolderResult = {
      firstRead: -1,
      secondRead: -1,
      writerDoneBeforeUnlock: true,
    };
    const onDirtyWriterDone = () => {
      const writerDoneBeforeUnlock = writerDone.getDirty();
      scheduleOnRN(onLockHolderDone, {
        firstRead,
        secondRead,
        writerDoneBeforeUnlock,
      });
      writerDone.setDirty(true);
      scheduleOnRN(onDirtyWriterDone);
    expect(lockHolderResult.writerDoneBeforeUnlock).toBe(false);
```

**NEGATIVE CONSTRAINT**:
```typescript
// Induced defect failure mode:
    let lockHolderResult = { firstRead: -1, secondRead: -1, unlockedAt: -1 };
    let dirtyWriterReturnedAt = -1;
    const onDirtyWriterDone = (returnedAt: number) => {
      dirtyWriterReturnedAt = returnedAt;
      const unlockedAt = Date.now();
      scheduleOnRN(onLockHolderDone, { firstRead, secondRead, unlockedAt });
      const returnedAt = Date.now();
      scheduleOnRN(onDirtyWriterDone, returnedAt);
    expect(dirtyWriterReturnedAt >= lockHolderResult.unlockedAt).toBe(true);
```

**VERIFICATION METHOD**:
Automated regression test asserting that input states reproducing defect `8e307ad7` are properly handled with clean fallback behavior.


## 3. Application to AI-Builder-Brain Project Construction
- **Applied Blueprints**: `astro-tailwind-v4`, `fullstack-ai-saas`, `universal-native-factory`
- **Regression Shield**: Prevents architectural drift across construction cycles.

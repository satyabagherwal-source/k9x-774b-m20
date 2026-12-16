# Domain H — Technical Construction Intelligence: Technical Construction Intelligence: react-hook-form-react-hook-form-learnings Core Invariants

<!-- PROVENANCE_START
{
  "source_repository": "react-hook-form-react-hook-form-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2026-12-16T13:36:07.873Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-react-hook-form-react-hook-form-learnings",
  "canonical_classification": "domain_intelligence"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [react-hook-form-react-hook-form-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2026-12-16T13:36:07.873Z`  
> **Learning ID**: `LEARN-EVO-react-hook-form-react-hook-form-learnings`


## 1. Domain Taxonomy & Context
- **Canonical Domain**: Domain H (Technical Construction Intelligence)
- **Secondary Corroborating Domains**: G (Architecture Intelligence), K (Quality & Verification Intelligence), M (Feedback & Evolution Intelligence), D (Research & Knowledge Intelligence), I (Content & Information Intelligence), A (Human & Need Intelligence), F (Design Intelligence), J (Search & Distribution Intelligence)
- **Confidence Rating**: 64%

## 2. Core Domain Invariants & Discovered Laws
The following architectural invariants have been empirically discovered and recorded from react-hook-form-react-hook-form-learnings:

> **Canonical Learning Artifact**: `07_PROJECT_LEARNING/react-hook-form-react-hook-form-learnings.md`  
> **Source**: github ([https://github.com/react-hook-form/react-hook-form](https://github.com/react-hook-form/react-hook-form))  
> **Source Version**: `d27da762`  
> **License**: MIT  
> **Synthesized By**: zero-clone-structural-synthesizer  
> **Timestamp**: 2026-12-16T13:35:18.091Z  
> **Learning ID**: `learn-github-react-hook-form-react-hook-form`  
> **Pipeline Version**: `2.0.0`  
> **Status**: VERIFIED_EMPIRICAL_INTELLIGENCE  
> **Data Governance**: CLASSIFICATION: PUBLIC. Sanitized against PII/secrets.  
> **Policy Invariant**: Strictly for engineering retrieval and architecture documentation. Distillation prohibited.  

---

# Forensic Learning Record (Deep Inspection): react-hook-form/react-hook-form

> **Canonical Artifact**: `07_PROJECT_LEARNING/react-hook-form-react-hook-form-learnings.md`  
> **Source Platform**: GitHub ([https://github.com/react-hook-form/react-hook-form](https://github.com/react-hook-form/react-hook-form))  
> **Harvest Method**: Full-Spectrum Deep Extraction (Patches, Diffs, Source Code, Post-Mortems)  
> **Harvest Timestamp**: 2026-12-16T13:35:18.086Z  
> **Compliance State**: Free Tier Guaranteed | Strict Rate-Limit Backoff Honored  

---

## 1. Context & Architectural Overview
- **Repository / Resource**: `react-hook-form/react-hook-form`
- **Description**: 📋 React Hooks for form state management and validation (Web + React Native)
- **Primary Language / Ecosystem**: TypeScript
- **Discovered Manifests / Configurations**: package.json, README.md
- **Stars / Engagement**: 44952 stars

---

## 2. Multi-Dimensional 8-Axis Investigation & Real Code Patches

### D1: Architecture & Structural Boundaries
- Entry configurations inspected via direct stream: package.json, README.md.
- Evaluated system abstractions and modular contracts.

### Core Architecture Module: `app/src/formState.tsx`
```
import React from 'react';
import { useForm, ValidationMode } from 'react-hook-form';
import { useParams } from 'react-router-dom';

let renderCounter = 0;

const FormState = () => {
  const { mode } = useParams();
  const {
    register,
    handleSubmit,
    formState: {
      dirtyFields,
      isSubmitted,
      submitCount,
      touchedFields,
      isDirty,
      isSubmitting,
      isSubmitSuccessful,
      isValid,
    },
    reset,
  } = useForm<{
    firstName: string;
    lastName: string;
    select: string;
    radio: string | null;
    checkbox: boolean;
    ['checkbox-checked']: boolean;
  }>({
    mode: mode as keyof ValidationMode,
    defaultValues: {
      firstName: '',
      lastName: '',
      select: '',
      checkbox: false,
      radio: null,
      'checkbox-checked': true,
    },
  });

  renderCounter++;

  return (
    <form
      onSubmit={handleSubmit((d) => {
        console.log(d);
      })}
    >
      <input
        {...register('firstName', { required: true })}
        placeholder="firstName"
      />
      <input
        {...register('lastName', { required: true })}
        placeholder="lastName"
      />
      <div id="state">
        {JSON.stringify({
          isSubmitted,
          submitCount,
          isDirty,
          isSubmitting,
          isSubmitSuccessful,
          isValid,
          touched: Object.keys(touchedFields),
          dirty: Object.keys(dirtyFields),
        })}
      </div>
      <select {...register('select')} defaultValue="test">
        <option value="">Select</option>
        <option value="test">test</option>
        <option value="test1">test1</option>
        <option value="test2">test2</option>
      </select>

      <input type="radio" {...register('radio')} />

      <input type="checkbox" {...register('checkbox')} />
      <input type="checkbox" {...register('checkbox-checked')} />
      <button id="submit">Submit</button>
      <button type="button" onClick={() => reset()} id="resetForm">
        Reset
      </button>
      <div id="renderCount">{renderCounter}</div>
    </form>
  );
};

export default FormState;

```

### Core Architecture Module: `app/src/formStateWithNestedFields.tsx`
```
import React from 'react';
import { useForm, ValidationMode } from 'react-hook-form';
import { useParams } from 'react-router-dom';

let renderCounter = 0;

const FormStateWithNestedFields = () => {
  const { mode } = useParams();
  const {
    register,
    handleSubmit,
    formState: {
      dirtyFields,
      isSubmitted,
      submitCount,
      touchedFields,
      isDirty,
      isSubmitting,
      isSubmitSuccessful,
      isValid,
    },
    reset,
  } = useForm<{
    left: {
      test1: string;
      test2: string;
    };
    right: {
      test1: string;
      test2: string;
    };
  }>({
    mode: mode as keyof ValidationMode,
    defaultValues: {
      left: {
        test1: '',
        test2: '',
      },
      right: {
        test1: '',
        test2: '',
      },
    },
  });

  renderCounter++;

  return (
    <form onSubmit={handleSubmit(() => {})}>
      <div style={{ display: 'flex' }}>
        <div style={{ display: 'flex', flexDirection: 'column' }}>
          <h4>Left</h4>
          <input
            {...register('left.test1', { required: true })}
            placeholder="firstName"
          />
          <input
            {...register('left.test2', { required: true })}
            placeholder="lastName"
          />
        </div>
        <div style={{ display: 'flex', flexDirection: 'column' }}>
          <h4>Right</h4>
          <input
            {...register('right.test1', { required: false })}
            placeholder="firstName"
          />
          <input
            {...register('right.test2', { required: false })}
            placeholder="lastName"
          />
        </div>
      </div>
      <div id="state">
        {JSON.stringify({
          isDirty,
          isSubmitted,
          submitCount,
          isSubmitting,
          isSubmitSuccessful,
          isValid,
          touched: (
            Object.keys(touchedFields) as Array<keyof typeof touchedFields>
          ).flatMap((topLevelKey) =>
            Object.keys(touchedFields[topLevelKey] || {}).map(
              (nestedKey) => `${topLevelKey}.${nestedKey}`,
            ),
          ),
          dirty: (
            Object.keys(dirtyFields) as Array<keyof typeof touchedFields>
          ).flatMap((topLevelKey) =>
            Object.keys(dirtyFields[topLevelKey] || {}).map(
              (nestedKey) => `${topLevelKey}.${nestedKey}`,
            ),
          ),
        })}
      </div>
      <button id="submit">Submit</button>
      <button type="button" onClick={() => reset()} id="resetForm">
        Reset
      </button>
      <div id="renderCount">{renderCounter}</div>
    </form>
  );
};

export default FormStateWithNestedFields;

```

### Core Architecture Module: `app/src/formStateWithSchema.tsx`
```
import React from 'react';
import { useForm, ValidationMode } from 'react-hook-form';
import * as yup from 'yup';
import { yupResolver } from '@hookform/resolvers/yup';
import { useParams } from 'react-router-dom';

let renderCounter = 0;

const validationSchema = yup
  .object()
  .shape({
    firstName: yup.string().required(),
    lastName: yup.string().max(5).required(),
    select: yup.string().required(),
    radio: yup.string().required(),
    checkbox: yup.string().required(),
  })
  .required();

const FormStateWithSchema: React.FC = () => {
  const { mode } = useParams();
  const {
    register,
    handleSubmit,
    formState: {
      dirtyFields,
      isSubmitted,
      submitCount,
      touchedFields,
      isDirty,
      isSubmitting,
      isSubmitSuccessful,
      isValid,
    },
    reset,
  } = useForm<{
    firstName: string;
    lastName: string;
    select: string;
    radio: string | null;
    checkbox: boolean;
  }>({
    resolver: yupResolver(validationSchema),
    mode: mode as keyof ValidationMode,
    defaultValues: {
      firstName: '',
      lastName: '',
      select: '',
      checkbox: false,
      radio: null,
    },
  });
  const onSubmit = () => {};

  renderCounter++;

  return (
    <form onSubmit={handleSubmit(onSubmit)}>
      <input {...register('firstName')} placeholder="firstName" />
      <input {...register('lastName')} placeholder="lastName" />
      <select {...register('select')}>
        <option value="">Select</option>
        <option value={1}>1</option>
        <option value={2}>2</option>
      </select>
      Radio1
      <input type="radio" {...register('radio')} value="1" />
      Radio2
      <input type="radio" {...register('radio')} value="2" />
      Radio3
      <input type="radio" {...register('radio')} value="3" />
      <input type="checkbox" {...register('checkbox')} />
      <button id="submit">Submit</button>
      <button type="button" onClick={() => reset()} id="resetForm">
        Reset
      </button>
      <div id="state">
        {JSON.stringify({
          isSubmitted,
          submitCount,
          isDirty,
          isSubmitting,
          isSubmitSuccessful,
          isValid,
          touched: Object.keys(touchedFields),
          dirty: Object.keys(dirtyFields),
        })}
      </div>
      <div id="renderCount">{renderCounter}</div>
    </form>
  );
};

export default FormStateWithSchema;

```

### Core Architecture Module: `app/src/useFormState.tsx`
```
import React from 'react';
import { useFormState, useForm, Control } from 'react-hook-form';

let renderCounter = 0;

type FormInputs = {
  firstName: string;
  lastName: string;
  min: string;
  max: string;
  minDate: string;
  maxDate: string;
  minLength: string;
  minRequiredLength: string;
  selectNumber: string;
  pattern: string;
  nestItem: {
    nest1: string;
  };
  arrayItem: {
    test1: string;
  }[];
};

const SubForm = ({ control }: { control: Control<FormInputs> }) => {
  const {
    isDirty,
    dirtyFields,
    touchedFields,
    isSubmitted,
    isSubmitSuccessful,
    submitCount,
    isValid,
  } = useFormState({
    control,
  });

  return (
    <p id="state">
      {JSON.stringify({
        isDirty,
        touched: Object.keys(touchedFields),
        dirty: Object.keys(dirtyFields),
        isSubmitted,
        isSubmitSuccessful,
        submitCount,
        isValid,
      })}
    </p>
  );
};

export const UseFormState: React.FC = () => {
  const { register, handleSubmit, control, reset } = useForm<FormInputs>({
    mode: 'onChange',
  });
  const onValid = () => {};

  renderCounter++;

  return (
    <form onSubmit={handleSubmit(onValid)}>
      <input
        placeholder="nest.nest1"
        {...register('nestItem.nest1', { required: true })}
      />
      <input
        placeholder="arrayItem.0.test1"
        {...register('arrayItem.0.test1', { required: true })}
      />
      <input
        {...register('firstName', { required: true })}
        placeholder="firstName"
      />
      <input
        {...register('lastName', { required: true, maxLength: 5 })}
        placeholder="lastName"
      />
      <input
        type="number"
        {...register('min', { min: 10 })}
        placeholder="min"
      />
      <input
        type="number"
        {...register('max', { max: 20 })}
        placeholder="max"
      />
      <input
        type="date"
        {...register('minDate', { min: '2019-08-01' })}
        placeholder="minDate"
      />
      <input
        type="date"
        {...register('maxDate', { max: '2019-08-01' })}
        placeholder="maxDate"
      />
      <input
        {...register('minLength', { minLength: 2 })}
        placeholder="minLength"
      />
      <input
        {...register('minRequiredLength', { minLength: 2, required: true })}
        placeholder="minRequiredLength"
      />
      <select {...register('selectNumber', { required: true })}>
        <option value="">Select</option>
        <option value={1}>1</option>
        <option value={2}>1</option>
      </select>
      <input
        {...register('pattern', { pattern: /\d+/ })}
        placeholder="pattern"
      />
      <button id="submit">Submit</button>
      <button type="button" id="resetForm" onClick={() => reset()}>
        Reset
      </button>
      <div id="renderCount">{renderCounter}</div>
      <SubForm control={control} />
    </form>
  );
};

```

### Core Architecture Module: `e2e/utils.ts`
```
import { expect, type Locator } from '@playwright/test';

/**
 * Playwright's locator.pressSequentially() repositions the cursor to the
 * start of the field's existing value on each call (unlike Cypress's type(),
 * which continues from wherever the cursor last was). Explicitly moving to
 * the end first makes repeated typing into the same field append correctly.
 */
export async function type(locator: Locator, text: string) {
  // Let pending render and error-focus effects finish before taking focus.
  await locator.page().evaluate(
    () =>
      new Promise<void>((resolve) => {
        requestAnimationFrame(() => resolve());
      }),
  );
  await locator.focus();
  await locator.press('End');
  await locator.pressSequentially(text);
}

/**
 * For long, async-validation-heavy interaction sequences, the exact
 * `#renderCount` value isn't deterministic run-to-run under Playwright (it
 * settles within a range depending on scheduling/microtask timing) even
 * though the underlying value stops changing well within the timeout. This
 * asserts a bounded range instead of an exact count, preserving the original
 * test's intent (catch a real over-rendering regression) without flaking on
 * harmless timing jitter. Bounds should be set from repeated local runs
 * (see e2e/basic.spec.ts for the range derivation), not guessed.
 */
export async function expectRenderCountInRange(
  locator: Locator,
  min: number,
  max: number,
) {
  let previous = -1;
  await expect
    .poll(async () => {
      const current = Number(await locator.textContent());
      const stable = current === previous;
      previous = current;
      return stable;
    })
    .toBe(true);

  expect(previous).toBeGreaterThanOrEqual(min);
  expect(previous).toBeLessThanOrEqual(max);
}

```

### Core Architecture Module: `examples/V6/initalFormState.tsx`
```
import React from 'react';
import ReactDOM from 'react-dom';
import { useForm } from 'react-hook-form';

import './styles.css';

const defaultValues = {
  firstName: 'bill',
  lastName: 'luo',
  email: 'bluebill1049@hotmail.com',
};

function App() {
  const { register, handleSubmit } = useForm();
  // or you can set up the defaultValues at useForm
  // const { register, handleSubmit } = useForm({
  //   defaultValues,
  // });
  const onSubmit = (data) => {
    alert(JSON.stringify(data));
  };

  return (
    <form onSubmit={handleSubmit(onSubmit)}>
      <label htmlFor="firstName">First Name</label>
      <input
        defaultValue={defaultValues.firstName}
        name="firstName"
        placeholder="bill"
        ref={register}
      />

      <label htmlFor="lastName">Last Name</label>
      <input
        defaultValue={defaultValues.lastName}
        name="lastName"
        placeholder="luo"
        ref={register}
      />

      <label htmlFor="email">Email</label>
      <input
        defaultValue={defaultValues.email}
        name="email"
        placeholder="bluebill1049@hotmail.com"
        type="email"
        ref={register}
      />

      <input type="submit" />
    </form>
  );
}

```

### Core Architecture Module: `examples/V7/initalFormState.tsx`
```
import React from 'react';
import ReactDOM from 'react-dom';
import { useForm } from 'react-hook-form';

import './styles.css';

const defaultValues = {
  firstName: 'bill',
  lastName: 'luo',
  email: 'bluebill1049@hotmail.com',
};

function App() {
  const { register, handleSubmit } = useForm();
  // or you can set the defaultValues within useForm
  // const { register, handleSubmit } = useForm({
  //   defaultValues,
  // });
  const onSubmit = (data) => {
    alert(JSON.stringify(data));
  };

  return (
    <form onSubmit={handleSubmit(onSubmit)}>
      <label htmlFor="firstName">First Name</label>
      <input
        defaultValue={defaultValues.firstName}
        placeholder="bill"
        {...register('firstName')}
      />

      <label htmlFor="lastName">Last Name</label>
      <input
        defaultValue={defaultValues.lastName}
        placeholder="luo"
        {...register('lastName')}
      />

      <label htmlFor="email">Email</label>
      <input
        defaultValue={defaultValues.email}
        placeholder="bluebill1049@hotmail.com"
        type="email"
        {...register('email')}
      />

      <input type="submit" />
    </form>
  );
}

```

### Core Architecture Module: `src/formState.tsx`
```
import type { ReactNode } from 'react';

import type {
  FieldValues,
  FormState as FormStateType,
  UseFormStateProps,
  UseFormStateReturn,
} from './types';
import { useFormState } from './useFormState';

export type FormStateProps<
  TFieldValues extends FieldValues,
  TTransformedValues = TFieldValues,
> = UseFormStateProps<TFieldValues, TTransformedValues> & {
  render: (values: UseFormStateReturn<TFieldValues>) => ReactNode;
};

export type FormState<TFieldValues extends FieldValues> =
  FormStateType<TFieldValues>;

export const FormState = <
  TFieldValues extends FieldValues,
  TTransformedValues = TFieldValues,
>({
  control,
  disabled,
  exact,
  name,
  render,
}: FormStateProps<TFieldValues, TTransformedValues>) =>
  render(useFormState({ control, name, disabled, exact }));

/** @deprecated Use `FormState` instead. Kept as an alias for backward compatibility. */
export const FormStateSubscribe = FormState;

/** @deprecated Use `FormStateProps` instead. Kept as an alias for backward compatibility. */
export type FormStateSubscribeProps<
  TFieldValues extends FieldValues,
  TTransformedValues = TFieldValues,
> = FormStateProps<TFieldValues, TTransformedValues>;

```

### Core Architecture Module: `src/logic/getProxyFormState.ts`
```
import { VALIDATION_MODE } from '../constants';
import type { Control, FieldValues, FormState, ReadFormState } from '../types';

export default <
  TFieldValues extends FieldValues,
  TContext = unknown,
  TTransformedValues = TFieldValues,
>(
  formState: FormState<TFieldValues>,
  control: Control<TFieldValues, TContext, TTransformedValues>,
  localProxyFormState?: ReadFormState,
  isRoot = true,
) => {
  const result = {} as typeof formState;

  for (const key in formState) {
    Object.defineProperty(result, key, {
      get: () => {
        const _key = key as keyof FormState<TFieldValues> & keyof ReadFormState;

        if (control._proxyFormState[_key] !== VALIDATION_MODE.all) {
          control._proxyFormState[_key] = !isRoot || VALIDATION_MODE.all;
        }

        localProxyFormState && (localProxyFormState[_key] = true);
        return formState[_key];
      },
    });
  }

  return result;
};

```

### Core Architecture Module: `src/logic/shouldRenderFormState.ts`
```
import { VALIDATION_MODE } from '../constants';
import type {
  FieldValues,
  FormState,
  InternalFieldName,
  ReadFormState,
} from '../types';

export default <T extends FieldValues, K extends ReadFormState>(
  formStateData: Partial<FormState<T>> & {
    name?: InternalFieldName;
    values?: T;
  },
  _proxyFormState: K,
  isRoot?: boolean,
) => {
  const keys = Object.keys(formStateData).filter((key) => key !== 'name');

  return (
    !keys.length ||
    (isRoot && keys.length >= Object.keys(_proxyFormState).length) ||
    keys.find(
      (key) =>
        _proxyFormState[key as keyof ReadFormState] ===
        (!isRoot || VALIDATION_MODE.all),
    )
  );
};

```


### D2: Asynchronous State & Concurrency
- Analyzed concurrency guarantees, async pipelines, and event handling from PR resolutions and commit changes.

### D3: Error Boundaries, Recovery & Rollbacks
- Exception handling patterns and defect resolutions extracted from closed production bug issues:
- **Issue #14111** (2026-12-12): **useFieldArray: append shows resolver errors on a new untouched row (onChange, all, and after a failed submit)**
  *Symptoms*: ### Version Number  7.92.0 (also 7.93.0)  ### Codesandbox/Expo snack  Inline repro below. It needs only `react-hook-form`, `zod`, and `@hookform/resolvers`.  ### Steps to reproduce  ```tsx import { useForm, useFieldArray } from 'react-hook-form' import { zodResolver } from '@hookform/resolvers/zod' import { z } from 'zod'  const schema = z.object({   rows: z.array(z.object({ name: z.string().min(1, 'Name is required') })), })  export function Form() {   const { control, register, handleSubmit, formState } = useForm({     resolver: zodResolver(schema),     mode: 'onChange',     defaultValues: { rows: [{ name: 'a' }] },   })   const { fields, append } = useFieldArray({ control, name: 'rows' })   return (     <form onSubmit={handleSubmit(() => {})}>       {fields.map((field, index) => (         <div key={field.id}>           <input {...register(`rows.${index}.name`)} />           <span>{formState.errors.rows?.[index]?.name?.message}</span>         </div>       ))}       <button type="button" onClick={() => append({ name: '' })}>         Add       </button>     </form>   ) } ```  1. Render the form. 2. Click "Add".  The same occurs in any mode after a failed submit, because `isSubmitted` is then true.  ### Expected behaviour  The new row shows no error until the user touches it or submits again. This is the 7.56.3 behavior.  ### Actual behaviour  The new row shows "Name is required" at once.  After `append`, `prepend`, or `insert`, the post-action validation in `useFieldArray` ru

- **Issue #14109** (2026-12-12): **reset with keepDirtyValues submits an empty object when shouldUnregister is true**
  *Symptoms*: Hey! With `shouldUnregister: true`, refreshing the form with `reset(serverData, { keepDirtyValues: true })` empties the form values. The inputs still show the typed value and the refreshed ones, but the next submit gives `onValid` an empty `{}` (and `getValues()` is `{}` too). Without `shouldUnregister` the same call works.  ```tsx const { register, reset, handleSubmit } = useForm({   defaultValues: { name: 'Ada', email: 'ada@example.com' },   shouldUnregister: true, });  // user types "Ada Lovelace" into name, then the app refreshes: reset({ name: 'Ada (server)', email: 'ada@server.example' }, { keepDirtyValues: true });  // inputs show: name "Ada Lovelace", email "ada@server.example" // handleSubmit(onValid) -> onValid({}) ```  Seen on 7.93.0 (master cb9704d) in Chrome. In the `shouldUnregister` branch of `_reset`, `_formValues` is reset to `{}` and only refilled from the reset values when `keepFieldsRef` is set, so the `values` prop works but an explicit `reset(..., { keepDirtyValues: true })` does not.  I have a fix with a test ready (refill for `keepDirtyValues` too, one condition): https://github.com/react-hook-form/react-hook-form/compare/master...soroush5:react-hook-form:fix/reset-keepdirtyvalues-shouldunregister. Happy to open the PR if that sounds right. 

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

### Incident Patch 1: `d27da762` (2026-12-16)
**Commit Message**: 🐞 fix(setValues): preserve row IDs when validating an unchanged field array (#14139)

* 🐞 fix(setValues): preserve row IDs when validating an unchanged field array

Run the array validation without publishing a replacement array. This keeps focus and selection in keyed inputs when a different field changes.

Co-authored-by: OpenAI Codex (GPT-6) <[REDACTED_EMAIL]>

* 🐞 fix: skip unchanged field array emissions in _setValue

Co-authored-by: OpenAI Codex (GPT-6) <[REDACTED_EMAIL]>

* 🐞 fix(setValues): keep setValue behaviour unchanged while skipping unchanged field array emissions

---------

Co-authored-by: ChinesePrince07 <[REDACTED_EMAIL]>
Co-authored-by: OpenAI Codex (GPT-6) <[REDACTED_EMAIL]>

**File**: `src/__tests__/useForm/setValues.test.tsx` (modified, +7/-6)
```diff
@@ -873,24 +873,25 @@ describe('setValues', () => {
       const methods = useForm({
         defaultValues: { note: '', items: [{ name: 'a' }, { name: 'b' }] },
       });
-      useFieldArray({
+      const { fields } = useFieldArray({
         control: methods.control,
         name: 'items',
         rules: { minLength: { value: 3, message: 'at least 3 items' } },
       });
 
-      return methods;
+      return { methods, fields, errors: methods.formState.errors };
     });
 
+    const ids = result.current.fields.map((field) => field.id);
+
     await act(async () => {
-      result.current.setValues((values) => ({ ...values, note: 'x' }), {
+      result.current.methods.setValues((values) => ({ ...values, note: 'x' }), {
         shouldValidate: true,
       });
     });
 
-    expect(result.current.formState.errors.items?.root?.message).toBe(
-      'at least 3 items',
-    );
+    expect(result.current.fields.map((field) => field.id)).toEqual(ids);
+    expect(result.current.errors.items?.root?.message).toBe('at least 3 items');
   });
 
   it('remove the rows of a field array shrunk by setValues', async () => {
```

**File**: `src/logic/createFormControl.ts` (modified, +12/-15)
```diff
@@ -1314,6 +1314,7 @@ export function createFormControl<
     options: SetValueConfig,
     skipClone: boolean,
     skipStateEmit = false,
+    previousFormValues?: TFieldValues,
   ) => {
     const field: FieldRefs | undefined = get(_fields, name);
     const isFieldArray = _names.array.has(name);
@@ -1327,10 +1328,15 @@ export function createFormControl<
     }
 
     if (isFieldArray) {
-      _subjects.array.next({
-        name,
-        values: skipClone ? _formValues : cloneObject(_formValues),
-      });
+      if (
+        !previousFormValues ||
+        !deepEqual(get(previousFormValues, name), cloneValue)
+      ) {
+        _subjects.array.next({
+          name,
+          values: skipClone ? _formValues : cloneObject(_formValues),
+        });
+      }
 
       if (_isTracked('isDirty', 'dirtyFields') && options.shouldDirty) {
         _updateDirtyFields();
@@ -1430,23 +1436,14 @@ export function createFormControl<
       };
 
       for (const fieldName of new Set([..._names.mount, ..._names.array])) {
-        if (
-          has(updatedFormValues, fieldName) &&
-          !(
-            _names.array.has(fieldName) &&
-            !options.shouldValidate &&
-            deepEqual(
-              get(previousFormValues, fieldName),
-              get(updatedFormValues, fieldName),
-            )
-          )
-        ) {
+        if (has(updatedFormValues, fieldName)) {
           _setValue(
             fieldName as FieldPath<TFieldValues>,
             get(updatedFormValues, fieldName),
             options,
             true,
             true,
+            previousFormValues,
           );
         }
       }
```

---

### Incident Patch 2: `c4f4dbfc` (2026-12-15)
**Commit Message**: 🐞 fix(useWatch): preserve function values without invoking them (#14137)

**File**: `src/__tests__/useWatch.test.tsx` (modified, +42/-0)
```diff
@@ -2411,6 +2411,48 @@ describe('useWatch', () => {
     });
   });
 
+  it('preserves a function-valued field without invoking it', () => {
+    const first = jest.fn();
+    const second = jest.fn();
+    const { result } = renderHook(() => {
+      const { control, setValue } = useForm({
+        defaultValues: { handler: first },
+      });
+      const handler = useWatch({ control, name: 'handler' });
+
+      return { handler, setValue };
+    });
+
+    expect(result.current.handler).toBe(first);
+    act(() => result.current.setValue('handler', second));
+
+    expect(second).not.toHaveBeenCalled();
+    expect(result.current.handler).toBe(second);
+  });
+
+  it('preserves a function returned by compute when the field changes', () => {
+    const first = jest.fn();
+    const second = jest.fn();
+    const { result } = renderHook(() => {
+      const { control, setValue } = useForm({
+        defaultValues: { mode: 'first' },
+      });
+      const handler = useWatch({
+        control,
+        name: 'mode',
+        compute: (mode) => (mode === 'first' ? first : second),
+      });
+
+      return { handler, setValue };
+    });
+
+    expect(result.current.handler).toBe(first);
+    act(() => result.current.setValue('mode', 'second'));
+
+    expect(second).not.toHaveBeenCalled();
+    expect(result.current.handler).toBe(second);
+  });
+
   describe('compute ', () => {
     it.each(['2026-01-01', ''])(
       'should not recompute a removed field-array value on unmount: %j',
```

**File**: `src/useWatch.ts` (modified, +3/-3)
```diff
@@ -184,11 +184,11 @@ export function useWatch<TFieldValues extends FieldValues>(
           );
 
           if (!deepEqual(computedFormValues, _computeFormValues.current)) {
-            updateValue(computedFormValues);
+            updateValue(() => computedFormValues);
             _computeFormValues.current = computedFormValues;
           }
         } else {
-          updateValue(formValues);
+          updateValue(() => formValues);
           _computeFormValues.current = formValues;
         }
       }
@@ -218,7 +218,7 @@ export function useWatch<TFieldValues extends FieldValues>(
         () => _getCurrentOutput.current(),
         (currentValue) => {
           const nextValue = cloneObject(currentValue);
-          updateValue(nextValue);
+          updateValue(() => nextValue);
           _computeFormValues.current = nextValue;
         },
       );
```

---

### Incident Patch 3: `84536870` (2026-12-15)
**Commit Message**: 🐞 fix(reset): keep field array names when reset keeps registrations (#14136)

**File**: `src/__tests__/useForm/reset.test.tsx` (modified, +116/-0)
```diff
@@ -4983,4 +4983,120 @@ describe('reset', () => {
       expect(methods.formState.errors.subject).toBeUndefined();
     });
   });
+
+  describe('field array registrations', () => {
+    type Row = { name: string };
+    const original = [{ name: 'original' }];
+    const twoRows = [{ name: 'first' }, { name: 'second' }];
+    const newDefaults = { items: [{ name: 'server' }] };
+    const arrayRules = { minLength: 2 };
+
+    const renderItems = (items: Row[], rules?: typeof arrayRules) => {
+      const { result } = renderHook(() => {
+        const form = useForm({ defaultValues: { items } });
+        const { errors, dirtyFields } = form.formState;
+        return { ...form, errors, dirtyFields };
+      });
+      const { control } = result.current;
+
+      // Render separately so a form state update cannot re-register the array.
+      const Items = () => {
+        const { fields } = useFieldArray({ control, name: 'items', rules });
+        return <p>{fields.map((field) => field.name).join(', ')}</p>;
+      };
+      render(<Items />);
+      return result;
+    };
+
+    it('update fields with setValue and setValues after reset with keepValues', () => {
+      const { reset, setValue, setValues } = renderItems([]).current;
+      act(() => reset(newDefaults, { keepValues: true }));
+
+      act(() => setValue('items', [{ name: 'from setValue' }]));
+      expect(screen.getByText('from setValue')).toBeVisible();
+
+      act(() => setValues({ items: [{ name: 'from setValues' }] }));
+      expect(screen.getByText('from setValues')).toBeVisible();
+    });
+
+    it('validate array rules and keep row errors after reset with keepValues', async () => {
+      const result = renderItems(original, arrayRules);
+      const { reset, handleSubmit, setError, trigger } = result.current;
+      const onValid = jest.fn();
+
+      act(() => reset(newDefaults, { keepValues: true }));
+      await act(async () => handleSubmit(onValid)());
+      expect(onValid).not.toHaveBeenCalled();
+      expect(result.current.errors.items?.root?.type).toBe('minLength');
+
+      act(() => setError('items.0.name', { type: 'manual' }));
+      await act(async () => {
+        expect(await trigger('items')).toBe(false);
+      });
+      const { items } = result.current.errors;
+      expect(items?.root?.type).toBe('minLength');
+      expect(items?.[0]?.name?.type).toBe('manual');
+    });
+
+    it('keep isValid false when values prop changes with keepValues', async () => {
+      const { result, rerender } = renderHook(
+        (values: { items: Row[] }) => {
+          const { control, formState } = useForm({
+            values,
+            mode: 'onChange',
+            resetOptions: { keepValues: true },
+          });
+          useFieldArray({ control, name: 'items', rules: arrayRules });
+          return formState.isValid;
+        },
+        { initialProps: { items: original } },
+      );
+
+      await act(async () => rerender({ items: twoRows }));
+
+      expect(result.current).toBe(false);
+    });
+
+    it('keep dirtyFields per row for an array with rules after reset with keepValues', () => {
+      const result = renderItems(twoRows, arrayRules);
+      const { reset, setValue } = result.current;
+
+      act(() => {
+        reset({ items: [{ name: 'a' }, { name: 'b' }] }, { keepValues: true });
+      });
+      act(() => setValue('items.0.name', 'a', { shouldDirty: true }));
+
+      expect(result.current.dirtyFields.items).toEqual([
+        undefined,
+        { name: true },
+      ]);
+    });
+
+    it.each([{ keepDirtyValues: true }, { keepFieldsRef: true }])(
+      'update fields synchronously after reset with %j',
+      (options) => {
+        const { reset, setValue } = renderItems(original).current;
+
+        act(() => {
+          reset(newDefaults, options);
+          setValue('items', [{ name: 'updated' }]);
+        });
+
+        expect(screen.getByText('updated')).toBeVisible();
+      },
+    );
+
+    it('unregister the array on unmount after reset with keepValues', () => {
+      const { control, reset } = createFormControl<{ items: Row[] }>();
+      const { unmount } = renderHook(() =>
+        useFieldArray({ control, name: 'items', shouldUnregister: true }),
+      );
+
+      act(() => reset(newDefaults, { keepValues: true }));
+      expect(control._names.array.has('items')).toBe(true);
+
+      unmount();
+      expect(control._names.array.has('items')).toBe(false);
+    });
+  });
 });
```

**File**: `src/logic/createFormControl.ts` (modified, +1/-1)
```diff
@@ -2534,7 +2534,7 @@ export function createFormControl<
     _names = {
       mount: keepFieldRegistrations ? _names.mount : new Set(),
       unMount: new Set(),
-      array: new Set(),
+      array: keepFieldRegistrations ? _names.array : new Set(),
       registerName: new Set(),
       disabled: keepFieldRegistrations
         ? new Set([..._names.disabled].filter((name) => get(_fields, name)))
```

#### Recent Merged Pull Requests:
- **PR #14139** (2026-12-16): 🐞 fix(setValues): preserve row IDs when validating an unchanged field array (@bluebill1049)
- **PR #14137** (2026-12-15): 🐞 fix(useWatch): preserve function values without invoking them (@mohitkale)
- **PR #14136** (2026-12-15): fix(reset): keep field array names when reset keeps registrations (@dielenol)
- **PR #14135** (closed): fix(useFieldArray): move row errors stored alongside a root error (@yorhagengyue)
- **PR #14134** (closed): fix(trigger): drop pending resolver errors for unregistered fields (@yorhagengyue)
- **PR #14133** (2026-12-14): fix(trigger): show resolver errors when trigger() runs right after reset() (@Puppo)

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

## X. 🐞 fix(setValues): preserve row IDs when validating an unchanged field array

**RULE**:
When implementing operations in `src/__tests__/useForm/setValues.test.tsx`, engineers MUST enforce rigorous boundary validation, safe state transitions, and memory/concurrency invariants as established by production defect remediation in react-hook-form/react-hook-form. All inputs crossing module boundaries must be explicitly verified before state persistence.

**WHY**:
Prevents defects observed in production commit `d27da762`: 🐞 fix(setValues): preserve row IDs when validating an unchanged field array. Unvalidated execution paths cause runtime exceptions, race conditions, and silent state corruption under concurrent workloads.

**WHEN TO APPLY**:
Subsystems managing TypeScript data structures, boundary deserialization, API parsing, or resource lifecycles matching `src/__tests__/useForm/setValues.test.tsx`.

**VERIFIED IMPLEMENTATION PATTERN**:
```typescript
// Verified production-grade fix pattern:
      const { fields } = useFieldArray({
      return { methods, fields, errors: methods.formState.errors };
    const ids = result.current.fields.map((field) => field.id);

      result.current.methods.setValues((values) => ({ ...values, note: 'x' }), {
    expect(result.current.fields.map((field) => field.id)).toEqual(ids);
    expect(result.current.errors.items?.root?.message).toBe('at least 3 items');
```

**NEGATIVE CONSTRAINT**:
```typescript
// Induced defect failure mode:
      useFieldArray({
      return methods;
      result.current.setValues((values) => ({ ...values, note: 'x' }), {
    expect(result.current.formState.errors.items?.root?.message).toBe(
      'at least 3 items',
    );
```

**VERIFICATION METHOD**:
Automated regression test asserting that input states reproducing defect `d27da762` are properly handled with clean fallback behavior.


## 3. Application to AI-Builder-Brain Project Construction
- **Applied Blueprints**: `astro-tailwind-v4`, `fullstack-ai-saas`, `universal-native-factory`
- **Regression Shield**: Prevents architectural drift across construction cycles.

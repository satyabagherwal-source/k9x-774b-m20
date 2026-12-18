# Domain H — Technical Construction Intelligence: Technical Construction Intelligence: nvidia-cuda-rust-learnings Core Invariants

<!-- PROVENANCE_START
{
  "source_repository": "nvidia-cuda-rust-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2026-12-18T18:19:50.263Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-nvidia-cuda-rust-learnings",
  "canonical_classification": "domain_intelligence"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [nvidia-cuda-rust-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2026-12-18T18:19:50.263Z`  
> **Learning ID**: `LEARN-EVO-nvidia-cuda-rust-learnings`


## 1. Domain Taxonomy & Context
- **Canonical Domain**: Domain H (Technical Construction Intelligence)
- **Secondary Corroborating Domains**: G (Architecture Intelligence), K (Quality & Verification Intelligence), D (Research & Knowledge Intelligence), I (Content & Information Intelligence), M (Feedback & Evolution Intelligence), A (Human & Need Intelligence), B (Product Intelligence), F (Design Intelligence), J (Search & Distribution Intelligence)
- **Confidence Rating**: 92%

## 2. Core Domain Invariants & Discovered Laws
The following architectural invariants have been empirically discovered and recorded from nvidia-cuda-rust-learnings:

> **Canonical Learning Artifact**: `07_PROJECT_LEARNING/nvidia-cuda-rust-learnings.md`  
> **Source**: github ([https://github.com/NVIDIA/cuda-rust](https://github.com/NVIDIA/cuda-rust))  
> **Source Version**: `42786cc8`  
> **License**: Apache-2.0  
> **Synthesized By**: zero-clone-structural-synthesizer  
> **Timestamp**: 2026-12-18T18:19:31.774Z  
> **Learning ID**: `learn-github-nvidia-cuda-rust`  
> **Pipeline Version**: `2.0.0`  
> **Status**: VERIFIED_EMPIRICAL_INTELLIGENCE  
> **Data Governance**: CLASSIFICATION: PUBLIC. Sanitized against PII/secrets.  
> **Policy Invariant**: Strictly for engineering retrieval and architecture documentation. Distillation prohibited.  

---

# Forensic Learning Record (Deep Inspection): NVIDIA/cuda-rust

> **Canonical Artifact**: `07_PROJECT_LEARNING/nvidia-cuda-rust-learnings.md`  
> **Source Platform**: GitHub ([https://github.com/NVIDIA/cuda-rust](https://github.com/NVIDIA/cuda-rust))  
> **Harvest Method**: Full-Spectrum Deep Extraction (Patches, Diffs, Source Code, Post-Mortems)  
> **Harvest Timestamp**: 2026-12-18T18:19:31.769Z  
> **Compliance State**: Free Tier Guaranteed | Strict Rate-Limit Backoff Honored  

---

## 1. Context & Architectural Overview
- **Repository / Resource**: `NVIDIA/cuda-rust`
- **Description**: NVIDIA's CUDA platform for Rust. Host runtime crates plus Tile (cutile-rs) and SIMT (cuda-oxide) kernel programming models in idiomatic Rust.
- **Primary Language / Ecosystem**: Rust
- **Discovered Manifests / Configurations**: Cargo.toml, README.md
- **Stars / Engagement**: 4212 stars

---

## 2. Multi-Dimensional 8-Axis Investigation & Real Code Patches

### D1: Architecture & Structural Boundaries
- Entry configurations inspected via direct stream: Cargo.toml, README.md.
- Evaluated system abstractions and modular contracts.

### Core Architecture Module: `cuda-core-derive/src/device_copy.rs`
```
// SPDX-FileCopyrightText: Copyright (c) 2024-2026 NVIDIA CORPORATION & AFFILIATES. All rights reserved.
// SPDX-License-Identifier: Apache-2.0

//! `#[derive(DeviceCopy)]` proc-macro.
//!
//! Emits the `unsafe impl DeviceCopy` plus a hidden field-type-check function
//! that fails to compile if any field is not itself `DeviceCopy`.

use proc_macro2::{Ident, Span, TokenStream};
use quote::quote;
use syn::{
    parse_str, Data, DataStruct, DataUnion, DeriveInput, Field, Fields, Generics, TypeParamBound,
};

pub fn impl_device_copy(input: &DeriveInput, import: TokenStream) -> TokenStream {
    let input_type = &input.ident;

    // Generate the code to type-check all fields of the derived struct/union. We can't perform
    // type checking at expansion-time, so instead we generate a dummy nested function with a
    // type-bound on DeviceCopy and call it with every type that's in the struct/union.
    // This will fail to compile if any of the nested types doesn't implement DeviceCopy.
    //
    // Enums need more than field checks: the all-zero representation must also
    // select a valid discriminant and payload. This derive does not analyze
    // enum layouts, so it conservatively rejects them. DeviceCopy does not
    // require every bit pattern to be valid (bool implements it); an enum with
    // a valid zero representation can have a manually justified unsafe impl.
    let check_types_code = match input.data {
        Data::Struct(ref data_struct) => type_check_struct(data_struct),
        Data::Union(ref data_union) => type_check_union(data_union),
        Data::Enum(_) => {
            return syn::Error::new_spanned(
                input_type,
                "`#[derive(DeviceCopy)]` cannot be applied to enums: this derive cannot \
                 prove that the all-zero representation selects a valid discriminant and \
                 payload. `DeviceCopy` requires byte-copyable values and a valid all-zero \
                 representation, but not validity of every bit pattern. If the enum meets \
                 the full safety contract, write `unsafe impl DeviceCopy for ... {}` by hand.",
            )
            .to_compile_error();
        }
    };

    // We need a function for the type-checking code to live in, so generate a complicated and
    // hopefully-unique name for that. The type identifier is used verbatim (not lowercased) so
    // distinct types differing only in case (e.g. `Foo` and `foo`) get distinct helper names
    // instead of colliding; the `non_snake_case` allow covers the casing.
    let type_test_func_name = format!("__verify_{input_type}_can_implement_devicecopy");
    let type_test_func_ident = Ident::new(&type_test_func_name, Span::call_site());

    // If the struct/enum/union is generic, we need to add the DeviceCopy bound to the generics
    // when implementing DeviceCopy.
    let generics = add_bound_to_generics(&input.generics, import.clone());
    let (impl_generics, type_generics, where_clause) = generics.split_for_impl();

    // Finally, generate the unsafe impl and the type-checking function.
    let generated_code = quote! {
        unsafe impl #impl_generics #import for #input_type #type_generics #where_clause {}

        #[doc(hidden)]
        #[allow(non_snake_case, dead_code, unused_variables)]
        fn #type_test_func_ident #impl_generics(value: &#input_type #type_generics) #where_clause {
            fn assert_impl<T: #import>() {}
            #check_types_code
        }
    };

    generated_code
}

fn add_bound_to_generics(generics: &Generics, import: TokenStream) -> Generics {
    let mut new_generics = generics.clone();
    let bound: TypeParamBound = parse_str(&quote! {#import}.to_string()).unwrap();

    for type_param in &mut new_generics.type_params_mut() {
        type_param.bounds.push(bound.clone())
    }

    new_generics
}

fn type_check_struct(s: &DataStruct) -> TokenStream {
    let checks = match s.fields {
        Fields::Named(ref named_fields) => {
            let fields: Vec<&Field> = named_fields.named.iter().collect();
            check_fields(&fields)
        }
        Fields::Unnamed(ref unnamed_fields) => {
            let fields: Vec<&Field> = unnamed_fields.unnamed.iter().collect();
            check_fields(&fields)
        }
        Fields::Unit => vec![],
    };
    quote!(
        #(#checks)*
    )
}

fn type_check_union(s: &DataUnion) -> TokenStream {
    let fields: Vec<&Field> = s.fields.named.iter().collect();
    let checks = check_fields(&fields);
    quote!(
        #(#checks)*
    )
}

fn check_fields(fields: &[&Field]) -> Vec<TokenStream> {
    fields
        .iter()
        .map(|field| {
            let field_type = &field.ty;
            quote! {assert_impl::<#field_type>();}
        })
        .collect()
}

```

### Core Architecture Module: `cuda-core-derive/src/lib.rs`
```
/*
 * SPDX-FileCopyrightText: Copyright (c) 2026 NVIDIA CORPORATION & AFFILIATES. All rights reserved.
 * SPDX-License-Identifier: Apache-2.0
 */

//! `#[derive(DeviceCopy)]` for `cuda_core::DeviceCopy`.
//!
//! Extracted from cuda-oxide's `cuda-macros` so the shared `cuda-core` can
//! re-export the derive next to the trait (the serde trait+derive pattern)
//! from a publishable crate.

mod device_copy;

use proc_macro::TokenStream;
use quote::quote;

/// Derive `cuda_core::DeviceCopy` for a type whose fields are all themselves
/// `DeviceCopy`.
#[proc_macro_derive(DeviceCopy)]
pub fn device_copy(input: TokenStream) -> TokenStream {
    let ast = syn::parse(input).unwrap();
    let code = device_copy::impl_device_copy(&ast, quote!(::cuda_core::DeviceCopy));
    code.into()
}

```

### Core Architecture Module: `cuda-core/src/allocation.rs`
```
/*
 * SPDX-FileCopyrightText: Copyright (c) 2026 NVIDIA CORPORATION & AFFILIATES. All rights reserved.
 * SPDX-License-Identifier: Apache-2.0
 */

//! Shared allocation ownership, byte views, and in-flight access tracking.

use crate::{Context, DriverError, Stream};
use cuda_bindings::CUdeviceptr;
use std::sync::{Arc, Mutex};

/// A foreign allocation whose owner keeps both its memory and CUDA context alive.
///
/// # Safety
/// The pointer, byte extent, and context must remain stable and valid for the
/// owner's lifetime. The pointer must address at least `len_bytes` bytes in that
/// context. Per-operation exclusion from foreign accesses remains the obligation
/// of callers constructing typed views over this memory.
pub unsafe trait DeviceAllocation: Send + Sync + 'static {
    fn device_ptr(&self) -> CUdeviceptr;
    fn len_bytes(&self) -> usize;
    fn context(&self) -> Arc<Context>;
    fn device_id(&self) -> usize {
        self.context().ordinal()
    }
}

struct Access {
    id: u64,
    stream: usize,
    write: bool,
    recording: bool,
    completion: Option<Arc<crate::Event>>,
}

#[derive(Default)]
struct Accesses {
    next_id: u64,
    active: Vec<Access>,
}

impl Accesses {
    fn register(
        &mut self,
        stream: usize,
        write: bool,
        recording: bool,
    ) -> Result<u64, DriverError> {
        // A synchronous wait on another thread may have completed a retired
        // operation before the worker got to its lease. Do not report a stale
        // conflict in that case. Errors leave the exclusion intact.
        self.active
            .retain(|a| !matches!(a.completion.as_ref().map(|e| e.query()), Some(Ok(true))));
        if !recording
            && self
                .active
                .iter()
                .any(|a| !a.recording && a.stream != stream && (write || a.write))
        {
            return Err(DriverError(
                cuda_bindings::cudaError_enum_CUDA_ERROR_NOT_READY,
            ));
        }
        let id = self.next_id.checked_add(1).ok_or(DriverError(
            cuda_bindings::cudaError_enum_CUDA_ERROR_INVALID_VALUE,
        ))?;
        self.next_id = id;
        self.active.push(Access {
            id,
            stream,
            write,
            recording,
            completion: None,
        });
        Ok(id)
    }
}

enum Owner {
    Synchronous,
    StreamOrdered(Arc<Stream>),
    Borrowed,
    Foreign(#[allow(dead_code)] Arc<dyn DeviceAllocation>),
}

struct Allocation {
    ptr: CUdeviceptr,
    bytes: usize,
    context: Arc<Context>,
    owner: Owner,
    accesses: Mutex<Accesses>,
}

impl Drop for Allocation {
    fn drop(&mut self) {
        if self.ptr == 0 || matches!(self.owner, Owner::Borrowed | Owner::Foreign(_)) {
            return;
        }
        let ptr = self.ptr;
        let context = self.context.clone();
        let allocation_stream = match &self.owner {
            Owner::StreamOrdered(s) => Some(s.clone()),
            _ => None,
        };
        // All safe users hold an independent access lease until completion.
        // Driver teardown is retired on a worker, never on the dropping thread.
        crate::completion::defer(move || {
            if let Err(error) = context.bind_to_thread() {
                context.record_err(Err::<(), _>(error));
                std::mem::forget((context, allocation_stream));
                return;
            }
            let result = if let Some(stream) = &allocation_stream {
                // SAFETY: the allocation is no longer accessed and the retained
                // stream is the one on which its allocation became valid.
                unsafe { crate::memory::free_async(ptr, stream.cu_stream()) }
            } else {
                // SAFETY: ownership of this synchronous allocation is unique.
                unsafe { crate::memory::free_sync(ptr) }
            };
            if let Err(error) = result {
                context.record_err(Err::<(), _>(error));
                std::mem::forget((context, allocation_stream));
            }
        });
    }
}

/// A byte view sharing an allocation owner and access tracker with every derived
/// typed buffer, tensor, and sliced view. Cloning does not copy device memory.
#[derive(Clone)]
pub struct RawDeviceBuffer {
    allocation: Arc<Allocation>,
    // Only user-visible views share this token. Completion leases retain the
    // allocation directly, so creating/dropping them cannot affect uniqueness.
    views: Arc<()>,
    offset: usize,
    len: usize,
}

impl std::fmt::Debug for RawDeviceBuffer {
    fn fmt(&self, f: &mut std::fmt::Formatter<'_>) -> std::fmt::Result {
        f.debug_struct("RawDeviceBuffer")
            .field("ptr", &self.cu_deviceptr())
            .field("len", &self.len)
            .field("context", &self.allocation.context)
            .finish_non_exhaustive()
    }
}

impl RawDeviceBuffer {
    fn new(ptr: CUdeviceptr, bytes: usize, context: Arc<Context>, owner: Owner) -> Self {
        assert!(
            ptr.checked_add(bytes as u64).is_some(),
            "device allocation extent overflows"
        );
        Self {
            allocation: Arc::new(Allocation {
                ptr,
                bytes,
                context,
                owner,
                accesses: Mutex::default(),
            }),
            views: Arc::new(()),
            offset: 0,
            len: bytes,
        }
    }

    /// Adopts a synchronous CUDA allocation.
    ///
    /// # Safety
    /// `ptr` must uniquely own `bytes` bytes allocated by `cuMemAlloc` in
    /// `context`, with no outstanding untracked accesses.
    pub unsafe fn from_raw_parts(ptr: CUdeviceptr, bytes: usize, context: Arc<Context>) -> Self {
        Self::new(ptr, bytes, context, Owner::Synchronous)
    }

    /// Adopts a stream-ordered CUDA allocation.
    ///
    /// # Safety
    /// `ptr` must uniquely own `bytes` bytes from `cuMemAllocAsync` or its pool
    /// variant on `stream`. The caller must establish allocation ordering for
    /// every use and retain the allocation through outstanding work.
    pub unsafe fn from_raw_parts_async(
        ptr: CUdeviceptr,
        bytes: usize,
        stream: Arc<Stream>,
    ) -> Self {
        Self::new(
            ptr,
            bytes,
            stream.context().clone(),
            Owner::StreamOrdered(stream),
        )
    }

    /// Borrows externally managed memory without taking ownership.
    ///
    /// # Safety
    /// Memory and context must outlive every derived view and queued use. No
    /// external access may conflict with accesses through this allocation.
    pub unsafe fn borrowed_from_raw_parts(
        ptr: CUdeviceptr,
        bytes: usize,
        context: Arc<Context>,
    ) -> Self {
        Self::new(ptr, bytes, context, Owner::Borrowed)
    }

    /// Retains an external owner and limits the logical view to `bytes` bytes.
    /// No CUDA calls are made, permitting metadata validation before submission.
    pub fn foreign(owner: Arc<dyn DeviceAllocation>, bytes: usize) -> Self {
        assert!(
            bytes <= owner.len_bytes(),
            "view exceeds foreign allocation"
        );
        Self::new(
            owner.device_ptr(),
            bytes,
            owner.context(),
            Owner::Foreign(owner),
        )
    }

    pub fn cu_deviceptr(&self) -> CUdeviceptr {
        self.allocation.ptr + self.offset as u64
    }
    pub fn len_bytes(&self) -> usize {
        self.len
    }
    pub fn is_empty(&self) -> bool {
        self.len == 0
    }
    pub fn context(&self) -> &Arc<Context> {
        &self.allocation.context
    }
    pub(crate) fn allocation_stream(&self) -> Option<&Arc<Stream>> {
        match &self.allocation.owner {
            Owner::StreamOrdered(stream) => Some(stream),
            _ => None,
        }
    }
    pub fn device_id(&self) -> usize {
        self.context().ordinal()
    }
    /// Identity of the owner/access tracker, unchanged across byte views.
    pub fn allocation_id(&self) -> usize {
        Arc::as_ptr(&self.allocation) as usize
    }

    /// Creates a bounds-checked view without changing allocation identity.
    pub fn slice_bytes(&self, offset: usize, bytes: usize) -> Result<Self, DriverError> {
        if offset.checked_add(bytes).is_none_or(|end| end > self.len) {
            return Err(DriverError(
                cuda_bindings::cudaError_enum_CUDA_ERROR_INVALID_VALUE,
            ));
        }
        Ok(Self {
            allocation: self.allocation.clone(),
            views: self.views.clone(),
            offset: self.offset + offset,
            len: bytes,
        })
    }

    /// Whether only this user-visible view owns the allocation. Completion leases
    /// do not count as user aliases; they still enforce in-flight exclusion.
    pub fn is_unique(&self) -> bool {
        Arc::strong_count(&self.views) == 1
    }

    /// Acquires an allocation-wide access, rejecting cross-stream conflicts.
    /// The returned lease must be retained until the submitted work completes.
    pub fn acquire(
        &self,
        stream: &Stream,
        write: bool,
        recording: bool,
    ) -> Result<AllocationLease, DriverError> {
        if self.context().as_ref() != stream.context().as_ref() {
            return Err(DriverError(
                cuda_bindings::cudaError_enum_CUDA_ERROR_INVALID_CONTEXT,
            ));
        }
        self.acquire_on_stream(stream.cu_stream() as usize, write, recording)
    }

    /// Registers bookkeeping for a known stream handle. This does not submit GPU
    /// work or grant permission to dereference pointers. Runtime adapters must
    /// separately validate the stream's context before submitting work.
    #[doc(hidden)]
    pub fn acquire_on_stream(
        &self,
        stream: usize,
        write: bool,
        recording: bool,
    ) -> Result<AllocationLease, DriverError> {
        let mut accesses = self
 
```

### Core Architecture Module: `cuda-core/src/api.rs`
```
/*
 * SPDX-FileCopyrightText: Copyright (c) 2026 NVIDIA CORPORATION & AFFILIATES. All rights reserved.
 * SPDX-License-Identifier: Apache-2.0
 */

//! High-level wrappers around CUDA driver API functions.
//!
//! Provides safe(r) Rust interfaces for initialization, kernel launch, memory
//! operations, device queries, and random number generation.

pub use cuda_bindings as sys;
use cuda_bindings::{
    cuDeviceGetAttribute, CUdevice, CUdevice_attribute,
    CUdevice_attribute_enum_CU_DEVICE_ATTRIBUTE_CLOCK_RATE,
    CUdevice_attribute_enum_CU_DEVICE_ATTRIBUTE_COMPUTE_CAPABILITY_MAJOR,
    CUdevice_attribute_enum_CU_DEVICE_ATTRIBUTE_COMPUTE_CAPABILITY_MINOR,
};
use std::ffi::{c_int, c_uint, c_void};
use std::mem::{self, MaybeUninit};
use std::sync::Arc;

use crate::error::*;
use crate::runtime::Stream;

/// Initializes the CUDA driver API. Must be called before any other driver call.
///
/// # Safety
/// Caller must ensure CUDA is available and `flags` is valid (typically `0`).
pub unsafe fn init(flags: c_uint) -> Result<(), DriverError> {
    cuda_bindings::cuInit(flags).result()
}

/// Returns the API version associated with the given CUDA context.
///
/// # Safety
/// `ctx` must be a valid CUDA context handle.
pub unsafe fn api_version(ctx: cuda_bindings::CUcontext) -> Result<c_uint, DriverError> {
    let mut api_version = 0 as c_uint;
    unsafe { cuda_bindings::cuCtxGetApiVersion(ctx, &mut api_version) }.result()?;
    Ok(api_version)
}

/// Launches a CUDA kernel with the given grid/block dimensions and parameters.
///
/// # Safety
/// `f`, `stream`, and all pointers in `kernel_params` must be valid.
#[inline]
pub unsafe fn launch_kernel(
    f: cuda_bindings::CUfunction,
    grid_dim: (c_uint, c_uint, c_uint),
    block_dim: (c_uint, c_uint, c_uint),
    shared_mem_bytes: c_uint,
    stream: cuda_bindings::CUstream,
    kernel_params: &mut [*mut c_void],
) -> Result<(), DriverError> {
    cuda_bindings::cuLaunchKernel(
        f,
        grid_dim.0,
        grid_dim.1,
        grid_dim.2,
        block_dim.0,
        block_dim.1,
        block_dim.2,
        shared_mem_bytes,
        stream,
        kernel_params.as_mut_ptr(),
        std::ptr::null_mut(),
    )
    .result()
}

/// Launch with programmatic stream serialization enabled for this kernel.
/// The driver entry point is resolved at runtime; a missing entry point is
/// reported as unsupported. Ordinary launches keep using [`launch_kernel`].
///
/// # Safety
/// The ordinary launch contract applies. Additionally, this kernel must wait
/// for predecessor completion before dependent accesses, and work before that
/// wait must not race predecessor work. Neither kernel may require overlap.
/// All resources must outlive their last use by either kernel.
#[inline]
pub unsafe fn launch_kernel_pdl(
    f: cuda_bindings::CUfunction,
    grid_dim: (c_uint, c_uint, c_uint),
    block_dim: (c_uint, c_uint, c_uint),
    shared_mem_bytes: c_uint,
    stream: cuda_bindings::CUstream,
    kernel_params: &mut [*mut c_void],
) -> Result<(), DriverError> {
    let mut attribute = programmatic_launch_attribute();
    let config = cuda_bindings::CUlaunchConfig_st {
        gridDimX: grid_dim.0,
        gridDimY: grid_dim.1,
        gridDimZ: grid_dim.2,
        blockDimX: block_dim.0,
        blockDimY: block_dim.1,
        blockDimZ: block_dim.2,
        sharedMemBytes: shared_mem_bytes,
        hStream: stream,
        attrs: &mut attribute,
        numAttrs: 1,
    };
    // SAFETY: the caller supplies valid launch handles/arguments. The driver
    // copies config, attributes, and parameter values before returning.
    let result = unsafe {
        cuda_bindings::cuLaunchKernelEx(
            &config,
            f,
            kernel_params.as_mut_ptr(),
            std::ptr::null_mut(),
        )
    };
    if result == cuda_bindings::cudaError_enum_CUDA_ERROR_NOT_FOUND {
        // There is no legacy launch with the requested overlap semantics.
        return Err(DriverError(
            cuda_bindings::cudaError_enum_CUDA_ERROR_NOT_SUPPORTED,
        ));
    }
    result.result()
}

fn programmatic_launch_attribute() -> cuda_bindings::CUlaunchAttribute_st {
    // The bindings intentionally keep this union opaque across CTK versions.
    // CUDA's stable layout is id:u32 at 0, padding at 4, value union at 8.
    // programmaticStreamSerializationAllowed is an int at union offset zero.
    const {
        assert!(std::mem::size_of::<cuda_bindings::CUlaunchAttribute_st>() >= 12);
    }
    // SAFETY: all-zero is a valid bit pattern for this C attribute storage.
    let mut attribute = unsafe { std::mem::zeroed::<cuda_bindings::CUlaunchAttribute_st>() };
    // SAFETY: writes stay within the checked storage; unaligned writes avoid
    // depending on bindgen's opaque wrapper alignment.
    unsafe {
        let base = (&mut attribute as *mut cuda_bindings::CUlaunchAttribute_st).cast::<u8>();
        base.cast::<u32>().write_unaligned(
            cuda_bindings::CUlaunchAttributeID_enum_CU_LAUNCH_ATTRIBUTE_PROGRAMMATIC_STREAM_SERIALIZATION
        );
        base.add(8).cast::<i32>().write_unaligned(1);
    }
    attribute
}

#[cfg(test)]
mod pdl_attribute_tests {
    #[test]
    fn programmatic_launch_attribute_has_driver_abi_layout() {
        let attribute = super::programmatic_launch_attribute();
        // SAFETY: the helper initializes every byte of the opaque C storage.
        let bytes = unsafe {
            std::slice::from_raw_parts(
                (&attribute as *const cuda_bindings::CUlaunchAttribute_st).cast::<u8>(),
                std::mem::size_of_val(&attribute),
            )
        };
        let id = cuda_bindings::CUlaunchAttributeID_enum_CU_LAUNCH_ATTRIBUTE_PROGRAMMATIC_STREAM_SERIALIZATION;
        assert_eq!(&bytes[..4], &id.to_ne_bytes());
        assert_eq!(&bytes[8..12], &1i32.to_ne_bytes());
        assert!(bytes[4..8].iter().chain(&bytes[12..]).all(|b| *b == 0));
    }
}

/// Asynchronously allocates `num_bytes` of device memory on the given stream.
///
/// Driver failures (out of memory included) come back as `Err` for the
/// caller to handle; the returned pointer becomes valid once the allocation
/// executes in stream order.
///
/// # Safety
/// `stream` must be a valid, non-destroyed CUDA stream.
pub unsafe fn malloc_async(
    num_bytes: usize,
    stream: &Arc<Stream>,
) -> Result<sys::CUdeviceptr, DriverError> {
    stream.context().bind_to_thread()?;
    crate::cudarc_shim::memory::malloc_async(stream.cu_stream(), num_bytes)
}

/// Asynchronously allocates `num_bytes` of device memory from a specific pool on the given stream.
///
/// Driver failures come back as `Err`, as for [`malloc_async`].
///
/// # Safety
/// `stream` must be a valid, non-destroyed CUDA stream. `pool` must be a valid memory pool.
pub unsafe fn malloc_from_pool_async(
    num_bytes: usize,
    pool: &Arc<crate::MemPool>,
    stream: &Arc<Stream>,
) -> Result<sys::CUdeviceptr, DriverError> {
    stream.context().bind_to_thread()?;
    crate::cudarc_shim::pool::malloc_from_pool_async(pool.cu_pool(), stream.cu_stream(), num_bytes)
}

/// Asynchronously sets `num_bytes` bytes at `dptr` to `value` on `stream`.
///
/// # Safety
/// `dptr` must point to a device allocation of at least `num_bytes` bytes
/// that stays valid until the operation completes on `stream`.
pub unsafe fn memset_d8_async(
    dptr: sys::CUdeviceptr,
    value: u8,
    num_bytes: usize,
    stream: &Arc<Stream>,
) -> Result<(), DriverError> {
    stream.context().bind_to_thread()?;
    crate::cudarc_shim::memory::memset_d8_async(dptr, value, num_bytes, stream.cu_stream())
}

/// Asynchronously frees device memory on the given stream.
///
/// # Safety
/// `dptr` must have been allocated with [`malloc_async`] or
/// [`malloc_from_pool_async`], `stream` must be ordered after every use of
/// the allocation, and `dptr` must not be used after this call.
pub unsafe fn free_async(dptr: sys::CUdeviceptr, stream: &Arc<Stream>) -> Result<(), DriverError> {
    stream.context().bind_to_thread()?;
    crate::cudarc_shim::memory::free_async(dptr, stream.cu_stream())
}

/// Asynchronously copies `num_elements` of type `T` from host to device memory.
///
/// # Safety
/// `src` must point to at least `num_elements` valid elements; `dst` must have sufficient capacity.
pub unsafe fn memcpy_htod_async<T>(
    dst: sys::CUdeviceptr,
    src: *const T,
    num_elements: usize,
    stream: &Arc<Stream>,
) -> Result<(), DriverError> {
    stream.context().bind_to_thread()?;
    let num_bytes = num_elements * mem::size_of::<T>();
    unsafe {
        crate::cudarc_shim::memory::memcpy_htod_async(dst, src, num_bytes, stream.cu_stream())
    }
}

/// Asynchronously copies `num_elements` of type `T` from device to host memory.
///
/// # Safety
/// `dst` must point to at least `num_elements` writable elements; `src` must be valid device memory.
pub unsafe fn memcpy_dtoh_async<T>(
    dst: *mut T,
    src: sys::CUdeviceptr,
    num_elements: usize,
    stream: &Arc<Stream>,
) -> Result<(), DriverError> {
    stream.context().bind_to_thread()?;
    let num_bytes = num_elements * mem::size_of::<T>();
    unsafe {
        crate::cudarc_shim::memory::memcpy_dtoh_async(dst, src, num_bytes, stream.cu_stream())
    }
}

/// Asynchronously copies `num_elements` of type `T` between device memory regions.
///
/// # Safety
/// Both `dst` and `src` must be valid device pointers with sufficient capacity.
pub unsafe fn memcpy_dtod_async<T>(
    dst: sys::CUdeviceptr,
    src: sys::CUdeviceptr,
    num_elements: usize,
    stream: &Arc<Stream>,
) -> Result<(), DriverError> {
    stream.context().bind_to_thread()?;
    let num_bytes = num_elements * mem::size_of::<T>();
    unsafe {
        crate::cudarc_shim::memory::memcpy_dtod_async(dst, src, num_bytes, stream.cu_stream())
    }
}

/// Wrappers around the cuRAND random number generation library.
pub mod curand {
    // TODO (hme): Probably move this into its own file at so
```

### Core Architecture Module: `cuda-core/src/completion.rs`
```
/*
 * SPDX-FileCopyrightText: Copyright (c) 2026 NVIDIA CORPORATION & AFFILIATES. All rights reserved.
 * SPDX-License-Identifier: Apache-2.0
 */

//! Completion-bound retirement without waiting in destructors.

use crate::{DriverError, Event, Stream};
use std::sync::{mpsc, Arc, OnceLock};
use std::time::Duration;

type Cleanup = Box<dyn FnOnce() + Send>;
struct Pending {
    event: Option<Arc<Event>>,
    cleanup: Cleanup,
}

fn enqueue(pending: Pending) {
    static QUEUE: OnceLock<Option<mpsc::Sender<Pending>>> = OnceLock::new();
    let queue = QUEUE.get_or_init(|| {
        let (sender, receiver) = mpsc::channel::<Pending>();
        std::thread::Builder::new()
            .name("cuda-resource-retirement".into())
            .spawn(move || {
                let mut pending = Vec::<Pending>::new();
                loop {
                    match receiver.recv_timeout(Duration::from_millis(1)) {
                        Ok(item) => pending.push(item),
                        Err(mpsc::RecvTimeoutError::Disconnected) => break,
                        Err(mpsc::RecvTimeoutError::Timeout) => {}
                    }
                    pending.extend(receiver.try_iter());
                    let mut i = 0;
                    while i < pending.len() {
                        let ready = pending[i]
                            .event
                            .as_ref()
                            .map_or(Ok(true), |event| event.query());
                        match ready {
                            Ok(false) => i += 1,
                            Ok(true) => {
                                let item = pending.swap_remove(i);
                                // Preserve the event's context until cleanup has finished.
                                let _ = std::panic::catch_unwind(std::panic::AssertUnwindSafe(
                                    item.cleanup,
                                ));
                            }
                            Err(_) => {
                                // Completion is unknown: leaking the owner and its access
                                // lease is safer than freeing memory or allowing conflicting work.
                                std::mem::forget(pending.swap_remove(i));
                            }
                        }
                    }
                }
                for item in pending {
                    std::mem::forget(item);
                }
            })
            .ok()
            .map(|_| sender)
    });
    if let Some(queue) = queue {
        if let Err(error) = queue.send(pending) {
            std::mem::forget(error.0);
        }
    } else {
        std::mem::forget(pending);
    }
}

pub(crate) fn defer(cleanup: impl FnOnce() + Send + 'static) {
    enqueue(Pending {
        event: None,
        cleanup: Box::new(cleanup),
    });
}

/// Keeps an owner or access lease alive until work already queued on `stream`
/// completes. Dropping the caller's future cannot shorten this lifetime.
///
/// Failure to record or observe completion intentionally leaks the owner;
/// releasing it could invalidate work that the driver has already accepted.
pub fn retain_until_complete(
    owner: impl Send + 'static,
    stream: &Stream,
) -> Result<(), DriverError> {
    let event = match stream.record_event(None) {
        Ok(event) => event,
        Err(error) => {
            std::mem::forget(owner);
            return Err(error);
        }
    };
    enqueue(Pending {
        event: Some(Arc::new(event)),
        cleanup: Box::new(move || drop(owner)),
    });
    Ok(())
}

pub(crate) fn retain_until_event(owner: impl Send + 'static, event: Arc<Event>) {
    enqueue(Pending {
        event: Some(event),
        cleanup: Box::new(move || drop(owner)),
    });
}

```

### Core Architecture Module: `cuda-core/src/context.rs`
```
/*
 * SPDX-FileCopyrightText: Copyright (c) 2026 NVIDIA CORPORATION & AFFILIATES. All rights reserved.
 * SPDX-License-Identifier: Apache-2.0
 */

//! Context queries and configuration shared by both programming models.

pub use crate::runtime::{Context, Context as CudaContext};
use crate::{DeviceLaunchLimits, DriverError, IntoResult, KeepAlive, Stream};
use std::{
    ffi::c_int,
    mem::MaybeUninit,
    sync::{atomic::Ordering, Arc},
};

/// The device's meaningful stream priorities, from
/// [`Context::stream_priority_range`].
///
/// CUDA orders priorities the opposite way round to intuition: **a lower
/// number is a higher priority**, so the range runs from
/// [`greatest`](Self::greatest) up to [`least`](Self::least) and
/// `greatest <= least` always holds.
///
/// A priority outside the range is not refused when a stream is created. The
/// driver clamps it to the nearest end and reports nothing, so a caller that
/// wants to know what it will get should ask [`clamp`](Self::clamp) rather
/// than assume the request survived.
///
/// A device without priority support reports `0` for both ends, which
/// [`is_supported`](Self::is_supported) reads as unsupported. Creating a
/// stream still succeeds there; every priority simply collapses to the same
/// one.
#[derive(Clone, Copy, Debug, PartialEq, Eq)]
pub struct StreamPriorityRange {
    /// Numerically largest value, the *lowest* priority.
    least: i32,
    /// Numerically smallest value, the *highest* priority.
    greatest: i32,
}

impl StreamPriorityRange {
    /// The lowest priority, which is the numerically largest value.
    pub fn least(&self) -> i32 {
        self.least
    }

    /// The highest priority, which is the numerically smallest value.
    pub fn greatest(&self) -> i32 {
        self.greatest
    }

    /// Whether this device implements stream priorities at all.
    ///
    /// False when the driver reports `0` for both ends, which is how
    /// `cuCtxGetStreamPriorityRange` answers on a device without support.
    /// A device with support always reports a range wider than one value.
    pub fn is_supported(&self) -> bool {
        self.least != self.greatest
    }

    /// Whether `priority` lies inside the range, and so survives stream
    /// creation unchanged.
    pub fn contains(&self, priority: i32) -> bool {
        (self.greatest..=self.least).contains(&priority)
    }

    /// The value the driver will actually apply for a request of `priority`.
    ///
    /// Answers the silent clamp in
    /// [`Context::new_stream_with_priority`] ahead of the call.
    pub fn clamp(&self, priority: i32) -> i32 {
        priority.clamp(self.greatest, self.least)
    }
}

/// A per-context device limit (`CU_LIMIT_*`), read with
/// [`Context::limit`] and written with [`Context::set_limit`].
///
/// Every limit is state on the device's **primary** context, so it is shared
/// by every [`Context`] for that device, by any runtime-API user of the
/// same device in this process, and across library boundaries. A limit set
/// here is not scoped to the handle that set it.
///
/// The driver is free to clamp or round a request. Read the limit back after
/// setting it to observe what was actually applied.
///
/// # Ordering constraints
///
/// [`PrintfFifoSize`](Self::PrintfFifoSize) and
/// [`MallocHeapSize`](Self::MallocHeapSize) must be set **before the first
/// kernel launch in the process that uses `printf` or device `malloc`**;
/// afterwards the driver rejects the write with `CUDA_ERROR_INVALID_VALUE`.
/// Because the limit lives on the shared primary context, "first launch"
/// counts launches made through any handle, not just this one.
///
/// # Omitted variants
///
/// `CU_LIMIT_SHMEM_SIZE`, `CU_LIMIT_CIG_ENABLED` and
/// `CU_LIMIT_CIG_SHMEM_FALLBACK_ENABLED` are absent. The first two are
/// query-only, all three concern CIG (graphics-interop) contexts, and none
/// predates CUDA 12.5, so naming them would need a header probe and a `cfg`
/// in the manner of `cuda_has_cuEventElapsedTime_v2`. The seven variants
/// below have been present since CUDA 11 and are the ones
/// `cuCtxSetLimit`'s own documentation specifies.
#[derive(Clone, Copy, Debug, PartialEq, Eq)]
pub enum ContextLimit {
    /// Stack size in bytes for each GPU thread (`CU_LIMIT_STACK_SIZE`).
    ///
    /// The driver raises this on its own whenever a launched kernel needs a
    /// larger frame and **does not lower it again**, so a read reflects the
    /// high-water mark of everything launched in this context so far. The
    /// reservation scales as roughly `bytes * mp_count * threads_per_mp` and
    /// is invisible to the allocation APIs: it simply reduces the device
    /// memory a later allocation can obtain. Lowering it after a deep-frame
    /// kernel has raised it is how that memory is handed back.
    StackSize,
    /// Size in bytes of the FIFO backing the device `printf`
    /// (`CU_LIMIT_PRINTF_FIFO_SIZE`).
    ///
    /// The FIFO is circular: once a launch fills it, the **oldest** output is
    /// overwritten and lost silently, with no error and no marker in the
    /// stream the host prints. Raising this is the only fix for a kernel
    /// whose output is truncated. Subject to the ordering constraint above.
    PrintfFifoSize,
    /// Size in bytes of the heap backing device `malloc` and `free`
    /// (`CU_LIMIT_MALLOC_HEAP_SIZE`). Subject to the ordering constraint
    /// above.
    MallocHeapSize,
    /// Maximum grid nesting depth at which a device-runtime thread may call
    /// `cudaDeviceSynchronize` (`CU_LIMIT_DEV_RUNTIME_SYNC_DEPTH`).
    ///
    /// Applies only to devices of compute capability below 9.0; elsewhere the
    /// driver returns `CUDA_ERROR_UNSUPPORTED_LIMIT`. Each level of depth
    /// reserves device memory, so a request the driver cannot back fails with
    /// `CUDA_ERROR_OUT_OF_MEMORY` and leaves the limit settable at a lower
    /// value.
    DevRuntimeSyncDepth,
    /// Maximum number of outstanding device-runtime launches from this
    /// context (`CU_LIMIT_DEV_RUNTIME_PENDING_LAUNCH_COUNT`), default 2048.
    ///
    /// Reserves device memory in proportion, and fails the same way as
    /// [`DevRuntimeSyncDepth`](Self::DevRuntimeSyncDepth) when the
    /// reservation cannot be met.
    DevRuntimePendingLaunchCount,
    /// L2 fetch granularity in bytes, 0 to 128
    /// (`CU_LIMIT_MAX_L2_FETCH_GRANULARITY`). A hint: the platform may ignore
    /// or clamp it, and a read need not return what was written.
    MaxL2FetchGranularity,
    /// Bytes of L2 set aside for persisting lines
    /// (`CU_LIMIT_PERSISTING_L2_CACHE_SIZE`). A hint, with the same caveat as
    /// [`MaxL2FetchGranularity`](Self::MaxL2FetchGranularity).
    PersistingL2CacheSize,
}

impl ContextLimit {
    /// Maps to the raw `CUlimit` the driver expects.
    fn to_raw(self) -> cuda_bindings::CUlimit {
        match self {
            ContextLimit::StackSize => cuda_bindings::CUlimit_enum_CU_LIMIT_STACK_SIZE,
            ContextLimit::PrintfFifoSize => cuda_bindings::CUlimit_enum_CU_LIMIT_PRINTF_FIFO_SIZE,
            ContextLimit::MallocHeapSize => cuda_bindings::CUlimit_enum_CU_LIMIT_MALLOC_HEAP_SIZE,
            ContextLimit::DevRuntimeSyncDepth => {
                cuda_bindings::CUlimit_enum_CU_LIMIT_DEV_RUNTIME_SYNC_DEPTH
            }
            ContextLimit::DevRuntimePendingLaunchCount => {
                cuda_bindings::CUlimit_enum_CU_LIMIT_DEV_RUNTIME_PENDING_LAUNCH_COUNT
            }
            ContextLimit::MaxL2FetchGranularity => {
                cuda_bindings::CUlimit_enum_CU_LIMIT_MAX_L2_FETCH_GRANULARITY
            }
            ContextLimit::PersistingL2CacheSize => {
                cuda_bindings::CUlimit_enum_CU_LIMIT_PERSISTING_L2_CACHE_SIZE
            }
        }
    }
}

/// Context scheduling policy (`CU_CTX_SCHED_*`), governing how the driver
/// waits when the calling host thread blocks on GPU work (a stream or
/// context synchronize).
///
/// Set via [`Context::set_sync_policy`], read via
/// [`Context::sync_policy`]. The trade-off is host CPU against wake
/// latency: [`Spin`](Self::Spin) burns a full core for the lowest latency,
/// [`BlockingSync`](Self::BlockingSync) frees the core but wakes later. On a
/// host with spare cores this trade rarely matters; on a CPU-constrained one
/// (few physical cores, a sync-heavy pipeline) it can cost double-digit
/// percentages of host CPU for no wall-clock benefit, which is the case
/// [`BlockingSync`](Self::BlockingSync) exists to fix.
#[derive(Clone, Copy, Debug, PartialEq, Eq)]
pub enum SyncPolicy {
    /// Driver-chosen default: spin if the process has more logical CPUs than
    /// active contexts, otherwise yield.
    Auto,
    /// Spin the calling thread while waiting. Lowest latency, highest CPU use.
    Spin,
    /// Yield the calling thread's timeslice while waiting.
    Yield,
    /// Block the calling thread on a synchronization primitive while
    /// waiting. Lowest CPU use, highest wake latency.
    BlockingSync,
}

impl SyncPolicy {
    fn to_raw(self) -> cuda_bindings::CUctx_flags_enum {
        match self {
            SyncPolicy::Auto => cuda_bindings::CUctx_flags_enum_CU_CTX_SCHED_AUTO,
            SyncPolicy::Spin => cuda_bindings::CUctx_flags_enum_CU_CTX_SCHED_SPIN,
            SyncPolicy::Yield => cuda_bindings::CUctx_flags_enum_CU_CTX_SCHED_YIELD,
            SyncPolicy::BlockingSync => cuda_bindings::CUctx_flags_enum_CU_CTX_SCHED_BLOCKING_SYNC,
        }
    }

    /// Decodes the scheduling bits (`CU_CTX_SCHED_MASK`) out of a raw flags
    /// word. `None` for a driver-reserved combination this enum does not
    /// name (the mask is 3 bits wide; only 4 of 8 values are assigned today).
    fn from_raw(raw: cuda_bindings::CUctx_flags_enum) -> Option<Self> {
        match raw & cuda_bindings::CUctx_flags_enum_CU_CTX_SCHED_MASK {
            cuda_bindings::CUctx_flags_enum_CU_CTX_SCHED_AUTO => Some(SyncPolicy::Auto),
          
```

### Core Architecture Module: `cuda-core/src/cudarc_shim.rs`
```
/*
 * SPDX-FileCopyrightText: Copyright (c) 2026 NVIDIA CORPORATION & AFFILIATES. All rights reserved.
 * SPDX-License-Identifier: Apache-2.0
 * Portions of this file are copyright per https://github.com/chelsea0x3b/cudarc
 */

//\! Low-level CUDA driver API wrappers.
//\!
//\! Thin `pub(crate)` modules around `cuda_bindings` calls. The public API
//\! lives in [`crate::runtime`].
//\!
//\! CUDA driver flag bindings have platform-dependent integer types, so FFI
//\! calls cast them as `_`.

use crate::error::*;

/// Low-level primary context retain/release operations.
#[allow(dead_code)]
pub(crate) mod primary_ctx {

    use super::{DriverError, IntoResult};
    use std::mem::MaybeUninit;

    /// Retains the primary context for the given device, incrementing its reference count.
    ///
    /// # Safety
    /// `dev` must be a valid CUDA device handle.
    pub unsafe fn retain(
        dev: cuda_bindings::CUdevice,
    ) -> Result<cuda_bindings::CUcontext, DriverError> {
        let mut ctx = MaybeUninit::uninit();
        cuda_bindings::cuDevicePrimaryCtxRetain(ctx.as_mut_ptr(), dev).result()?;
        Ok(ctx.assume_init())
    }

    /// Releases the primary context for the given device.
    ///
    /// # Safety
    /// Must be paired with a prior `retain` call.
    pub unsafe fn release(dev: cuda_bindings::CUdevice) -> Result<(), DriverError> {
        cuda_bindings::cuDevicePrimaryCtxRelease_v2(dev).result()
    }
}

/// Low-level device query operations.
#[allow(dead_code)]
pub(crate) mod device {

    use super::{DriverError, IntoResult};
    use std::{
        ffi::{c_int, CStr},
        mem::MaybeUninit,
        string::String,
    };

    /// Returns the device handle for the given ordinal.
    pub fn get(ordinal: c_int) -> Result<cuda_bindings::CUdevice, DriverError> {
        let mut dev = MaybeUninit::uninit();
        unsafe {
            cuda_bindings::cuDeviceGet(dev.as_mut_ptr(), ordinal).result()?;
            Ok(dev.assume_init())
        }
    }

    /// Returns the number of CUDA-capable devices.
    pub fn get_count() -> Result<c_int, DriverError> {
        let mut count = MaybeUninit::uninit();
        unsafe {
            cuda_bindings::cuDeviceGetCount(count.as_mut_ptr()).result()?;
            Ok(count.assume_init())
        }
    }

    /// Returns the total memory in bytes on the device.
    ///
    /// # Safety
    /// `dev` must be a valid device handle.
    pub unsafe fn total_mem(dev: cuda_bindings::CUdevice) -> Result<usize, DriverError> {
        let mut bytes = MaybeUninit::uninit();
        cuda_bindings::cuDeviceTotalMem_v2(bytes.as_mut_ptr(), dev).result()?;
        Ok(bytes.assume_init())
    }

    /// Queries a device attribute value.
    ///
    /// # Safety
    /// `dev` must be a valid device handle.
    pub unsafe fn get_attribute(
        dev: cuda_bindings::CUdevice,
        attrib: cuda_bindings::CUdevice_attribute,
    ) -> Result<i32, DriverError> {
        let mut value = MaybeUninit::uninit();
        cuda_bindings::cuDeviceGetAttribute(value.as_mut_ptr(), attrib, dev).result()?;
        Ok(value.assume_init())
    }

    /// Returns the device name as a string.
    pub fn get_name(dev: cuda_bindings::CUdevice) -> Result<String, DriverError> {
        const BUF_SIZE: usize = 128;
        let mut buf = [0u8; BUF_SIZE];
        unsafe {
            cuda_bindings::cuDeviceGetName(buf.as_mut_ptr() as _, BUF_SIZE as _, dev).result()?;
        }
        let name = CStr::from_bytes_until_nul(&buf).expect("No null byte was present");
        Ok(String::from_utf8_lossy(name.to_bytes()).into())
    }

    /// Returns the UUID of the device.
    pub fn get_uuid(dev: cuda_bindings::CUdevice) -> Result<cuda_bindings::CUuuid, DriverError> {
        let id: cuda_bindings::CUuuid;
        unsafe {
            let mut uuid = MaybeUninit::uninit();
            cuda_bindings::cuDeviceGetUuid_v2(uuid.as_mut_ptr(), dev).result()?;
            id = uuid.assume_init();
        }
        Ok(id)
    }
}

/// Low-level function attribute operations.
#[allow(dead_code)]
pub(crate) mod function {

    use super::{DriverError, IntoResult};

    /// Sets a function attribute value.
    ///
    /// # Safety
    /// `f` must be a valid function handle.
    pub unsafe fn set_function_attribute(
        f: cuda_bindings::CUfunction,
        attribute: cuda_bindings::CUfunction_attribute_enum,
        value: i32,
    ) -> Result<(), DriverError> {
        unsafe {
            cuda_bindings::cuFuncSetAttribute(f, attribute, value).result()?;
        }
        Ok(())
    }

    /// Sets the preferred cache configuration for a function.
    ///
    /// # Safety
    /// `f` must be a valid function handle.
    pub unsafe fn set_function_cache_config(
        f: cuda_bindings::CUfunction,
        attribute: cuda_bindings::CUfunc_cache_enum,
    ) -> Result<(), DriverError> {
        unsafe {
            cuda_bindings::cuFuncSetCacheConfig(f, attribute).result()?;
        }
        Ok(())
    }
}

/// Low-level CUDA context management operations.
#[allow(dead_code)]
pub(crate) mod ctx {
    use super::{DriverError, IntoResult};
    use std::mem::MaybeUninit;

    /// Sets the current CUDA context for the calling thread.
    ///
    /// # Safety
    /// `ctx` must be a valid context handle.
    pub unsafe fn set_current(ctx: cuda_bindings::CUcontext) -> Result<(), DriverError> {
        cuda_bindings::cuCtxSetCurrent(ctx).result()
    }

    /// Returns the CUDA context bound to the calling thread, or `None`.
    pub fn get_current() -> Result<Option<cuda_bindings::CUcontext>, DriverError> {
        let mut ctx = MaybeUninit::uninit();
        unsafe {
            cuda_bindings::cuCtxGetCurrent(ctx.as_mut_ptr()).result()?;
            let ctx: cuda_bindings::CUcontext = ctx.assume_init();
            if ctx.is_null() {
                Ok(None)
            } else {
                Ok(Some(ctx))
            }
        }
    }

    /// Sets flags on the current context.
    pub fn set_flags(flags: cuda_bindings::CUctx_flags) -> Result<(), DriverError> {
        unsafe { cuda_bindings::cuCtxSetFlags(flags as _).result() }
    }

    /// Blocks until all work in the current context is complete.
    pub fn synchronize() -> Result<(), DriverError> {
        unsafe { cuda_bindings::cuCtxSynchronize() }.result()
    }
}

/// Low-level CUDA stream operations.
#[allow(dead_code)]
pub(crate) mod stream {
    use super::{DriverError, IntoResult};
    use std::ffi::c_void;
    use std::mem::MaybeUninit;

    /// The kind of CUDA stream to create.
    pub enum StreamKind {
        /// > Default stream creation flag.
        Default,

        /// > Specifies that work running in the created stream
        /// > may run concurrently with work in stream 0 (the NULL stream),
        /// > and that the created stream should perform no implicit
        /// > synchronization with stream 0.
        NonBlocking,
    }

    impl StreamKind {
        fn flags(self) -> cuda_bindings::CUstream_flags {
            match self {
                Self::Default => cuda_bindings::CUstream_flags_enum_CU_STREAM_DEFAULT,
                Self::NonBlocking => cuda_bindings::CUstream_flags_enum_CU_STREAM_NON_BLOCKING,
            }
        }
    }

    /// Returns the null (default) stream handle.
    pub fn null() -> cuda_bindings::CUstream {
        std::ptr::null_mut()
    }

    /// Creates a new CUDA stream of the given kind.
    pub fn create(kind: StreamKind) -> Result<cuda_bindings::CUstream, DriverError> {
        let mut stream = MaybeUninit::uninit();
        unsafe {
            cuda_bindings::cuStreamCreate(stream.as_mut_ptr(), kind.flags() as _).result()?;
            Ok(stream.assume_init())
        }
    }

    /// Blocks until all work on the stream is complete.
    ///
    /// # Safety
    /// `stream` must be a valid stream handle.
    pub unsafe fn synchronize(stream: cuda_bindings::CUstream) -> Result<(), DriverError> {
        cuda_bindings::cuStreamSynchronize(stream).result()?;
        #[cfg(test)]
        super::fence_trace::record(super::fence_trace::Call::Synchronize(stream as usize));
        Ok(())
    }

    /// Queries stream completion without blocking: `Ok(true)` when all prior
    /// work has completed, `Ok(false)` when work is still in flight
    /// (`CUDA_ERROR_NOT_READY`).
    ///
    /// # Safety
    /// `stream` must be a valid stream handle.
    pub unsafe fn query(stream: cuda_bindings::CUstream) -> Result<bool, DriverError> {
        match cuda_bindings::cuStreamQuery(stream) {
            cuda_bindings::cudaError_enum_CUDA_SUCCESS => Ok(true),
            cuda_bindings::cudaError_enum_CUDA_ERROR_NOT_READY => Ok(false),
            code => {
                code.result()?;
                unreachable!("non-error CUresult handled above")
            }
        }
    }

    /// Destroys a CUDA stream.
    ///
    /// # Safety
    /// `stream` must be valid and not in use.
    pub unsafe fn destroy(stream: cuda_bindings::CUstream) -> Result<(), DriverError> {
        cuda_bindings::cuStreamDestroy_v2(stream).result()
    }

    /// Makes a stream wait on an event.
    ///
    /// # Safety
    /// Both handles must be valid.
    pub unsafe fn wait_event(
        stream: cuda_bindings::CUstream,
        event: cuda_bindings::CUevent,
        flags: cuda_bindings::CUevent_wait_flags,
    ) -> Result<(), DriverError> {
        cuda_bindings::cuStreamWaitEvent(stream, event, flags as _).result()?;
        #[cfg(test)]
        super::fence_trace::record(super::fence_trace::Call::Wait {
            stream: stream as usize,
            event: event as usize,
        });
        Ok(())
    }

    /// Attaches memory to a stream for managed memory visibility.
    ///
    /// # Safety
    /// `dptr` must be a valid managed memory pointer.
    pub unsafe fn attach_mem_async(
        stream: cuda_bindings::CUstream,
        dptr: cuda_bindings::CUdeviceptr,
        num_bytes: usize,
        flags: cuda_bindings::C
```

### Core Architecture Module: `cuda-core/src/device_buffer.rs`
```
/*
 * SPDX-FileCopyrightText: Copyright (c) 2026 NVIDIA CORPORATION & AFFILIATES. All rights reserved.
 * SPDX-License-Identifier: Apache-2.0
 */

//! Owning device memory buffer with ergonomic host-device transfer methods.
//!
//! [`DeviceBuffer<T>`] is analogous to `Vec<T>` on the host: it owns a
//! contiguous allocation of `len` elements on the device and frees it on
//! drop. The stream is an explicit parameter on every transfer operation,
//! making data-flow and synchronization transparent. Buffers allocated with
//! [`DeviceBuffer::uninitialized_async`] retain their allocation stream for
//! deallocation.
//!
//! Drop does not wait for GPU work. Safe launch and transfer APIs retain the
//! shared allocation owner and access leases independently until completion.
//! Unsafe raw-pointer callers must retain storage and order accesses themselves.
//!
//! # Quick start
//!
//! ```ignore
//! let a_dev = DeviceBuffer::from_host(&stream, &a_host)?;
//! let c_dev = DeviceBuffer::<f32>::zeroed(&stream, N)?;
//! // ... kernel launch ...
//! let c_host = c_dev.to_host_vec(&stream)?;
//! ```

use std::marker::PhantomData;
use std::mem::MaybeUninit;
use std::num::Wrapping;
use std::sync::Arc;

use bytemuck::{AnyBitPattern, NoUninit};
use cuda_bindings::CUdeviceptr;
use cuda_repr::DeviceRepr;

use crate::context::Context;
use crate::error::DriverError;
use crate::pinned_host_buffer::PinnedHostBuffer;
use crate::stream::Stream;

/// Marker trait for values that can be safely copied between host and device
/// memory as raw bytes.
///
/// Types implementing `DeviceCopy` must not contain Rust-owned allocations,
/// references, or other values whose validity depends on host-side ownership or
/// drop semantics. This is the device-memory equivalent of a plain-old-data
/// contract.
///
/// # Safety
///
/// Implementors must be safe to duplicate with a byte-for-byte copy, and the
/// all-zero bit pattern must be a valid value because [`DeviceBuffer::zeroed`]
/// initializes memory with zero bytes. Types whose zero pattern is invalid,
/// such as `NonZeroU32`, cannot implement `DeviceCopy`.
///
/// `DeviceCopy` does not promise that every bit pattern is valid. `bool`
/// implements it although only `0` and `1` are `bool` values. That is sound
/// because a typed `DeviceBuffer<T>` holds valid `T` values by construction:
/// the safe constructors copy `T` values from the host or write zero bytes, a
/// kernel that writes through `&mut T` writes a `T`, and the raw constructors
/// are `unsafe`, so their caller vouches for the contents. The one place
/// arbitrary bytes could become typed values is the safe reinterpreting casts,
/// [`DeviceBuffer::cast_elem`] and [`DeviceBuffer::cast_chunks`]. They require
/// the source to implement [`bytemuck::NoUninit`] and the target to implement
/// [`bytemuck::AnyBitPattern`]. This excludes uninitialized source bytes and
/// padding, and rejects `bool` as a target, so a `DeviceBuffer<bool>` can only
/// come from memory written as `bool`.
pub unsafe trait DeviceCopy: Copy {}

macro_rules! impl_device_copy {
    ($($ty:ty),+ $(,)?) => {
        $(
            unsafe impl DeviceCopy for $ty {}
        )+
    };
}

impl_device_copy!(
    (),
    i8,
    i16,
    i32,
    i64,
    i128,
    isize,
    u8,
    u16,
    u32,
    u64,
    u128,
    usize,
    f32,
    f64
);

// Zero is `false`, and the trait documentation explains why the `0`/`1`
// validity requirement does not stop `bool` from being `DeviceCopy`. It is not
// `bytemuck::AnyBitPattern`, so the reinterpreting casts cannot produce it.
unsafe impl DeviceCopy for bool {}

unsafe impl<T: DeviceCopy, const N: usize> DeviceCopy for [T; N] {}
unsafe impl<T: ?Sized> DeviceCopy for *const T {}
unsafe impl<T: ?Sized> DeviceCopy for *mut T {}

// Wrapper types that don't change the byte representation: a value of the
// wrapper has the same layout and validity invariants as the inner `T`.
// `PhantomData<T>` is a zero-sized marker -- always trivially copyable
// regardless of `T`. `MaybeUninit<T>` accepts any bit pattern by design.
// `Wrapping<T>` is a `#[repr(transparent)]` newtype.
unsafe impl<T: ?Sized> DeviceCopy for PhantomData<T> {}
unsafe impl<T: DeviceCopy> DeviceCopy for MaybeUninit<T> {}
unsafe impl<T: DeviceCopy> DeviceCopy for Wrapping<T> {}

macro_rules! impl_device_copy_tuple {
    ($($name:ident),+ $(,)?) => {
        unsafe impl<$($name: DeviceCopy),+> DeviceCopy for ($($name,)+) {}
    };
}

impl_device_copy_tuple!(A);
impl_device_copy_tuple!(A, B);
impl_device_copy_tuple!(A, B, C);
impl_device_copy_tuple!(A, B, C, D);
impl_device_copy_tuple!(A, B, C, D, E);
impl_device_copy_tuple!(A, B, C, D, E, F);
impl_device_copy_tuple!(A, B, C, D, E, F, G);
impl_device_copy_tuple!(A, B, C, D, E, F, G, H);

#[cfg(feature = "f16")]
unsafe impl DeviceCopy for f16 {}
unsafe impl DeviceCopy for half::bf16 {}
unsafe impl DeviceCopy for half::f16 {}

// SAFETY: these transparent numeric storage wrappers own no resources, have
// valid all-zero representations, and can be duplicated byte-for-byte. Packed
// FP4 remains one byte holding two logical values; copying does not unpack it.
impl_device_copy!(
    crate::tf32,
    crate::f8e4m3fn,
    crate::f8e5m2,
    crate::f8e8m0fnu,
    crate::f8e5m3fnu,
    crate::f4e2m1fnx2
);

/// Owning handle to a contiguous device allocation of `T` elements.
///
/// Shares an allocation owner, its CUDA context, and an access tracker with
/// tensor and byte views. Safe submissions retain independent access leases
/// until completion, including when a launch future is dropped or forgotten.
/// Drop retires deallocation on a worker without waiting on the caller's
/// thread. Unsafe raw-pointer users must retain storage through their own work.
///
/// Device buffers may only transfer plain device-copyable values. Owning host
/// types such as [`String`] are rejected because copying their bytes to and
/// from device memory would not preserve Rust ownership invariants.
///
/// ```compile_fail
/// # use cuda_core::{Stream, DeviceBuffer};
/// # fn rejects_non_device_copy(stream: &Stream) {
/// let _ = DeviceBuffer::<String>::zeroed(stream, 1);
/// # }
/// ```
pub struct DeviceBuffer<T> {
    storage: crate::RawDeviceBuffer,
    shared_access_writes: bool,
    ptr: CUdeviceptr,
    len: usize,
    num_bytes: usize,
    _marker: PhantomData<T>,
}

// SAFETY: CUdeviceptr is a u64 handle valid across threads when the owning
// context is bound. The PhantomData<T> is Send if T is Send.
unsafe impl<T: Send> Send for DeviceBuffer<T> {}
// SAFETY: &DeviceBuffer only exposes cu_deviceptr() and len(), both of which
// return Copy values. No interior mutability.
unsafe impl<T: Send + Sync> Sync for DeviceBuffer<T> {}

impl<T> DeviceBuffer<T> {
    fn enqueue_access(
        &self,
        stream: &Stream,
        write: bool,
        enqueue: impl FnOnce() -> Result<(), DriverError>,
    ) -> Result<(), DriverError> {
        let lease = self.storage.acquire(stream, write, false)?;
        self.storage.context().bind_to_thread()?;
        let submitted = enqueue();
        let retained = lease.retain_until_complete(stream);
        submitted.and(retained)
    }

    /// The shared byte storage and allocation identity underlying this view.
    pub fn storage(&self) -> &crate::RawDeviceBuffer {
        &self.storage
    }
    /// Whether a shared kernel reference may mutate elements through interior
    /// mutability. Representation wrappers and unclassified raw types are
    /// conservative; ordinary DeviceCopy values can share read accesses.
    #[doc(hidden)]
    pub fn shared_access_writes(&self) -> bool {
        self.shared_access_writes
    }

    /// Erases the element type without copying or releasing storage.
    pub fn into_storage(self) -> crate::RawDeviceBuffer {
        self.storage
    }

    /// Constructs a typed view over shared byte storage.
    ///
    /// # Safety
    /// Every initialized element must be a valid `T`; the caller must preserve
    /// element validity across all aliases (including future writes through
    /// aliases with another element type). The storage must be initialized before
    /// any read, and raw foreign accesses must obey its access-exclusion contract.
    pub unsafe fn from_storage(
        storage: crate::RawDeviceBuffer,
        len: usize,
    ) -> Result<Self, DriverError> {
        let num_bytes = allocation_size::<T>(len)?;
        let ptr = storage.cu_deviceptr();
        if num_bytes != storage.len_bytes()
            || (num_bytes != 0 && !(ptr as usize).is_multiple_of(std::mem::align_of::<T>()))
        {
            return Err(DriverError(
                cuda_bindings::cudaError_enum_CUDA_ERROR_INVALID_VALUE,
            ));
        }
        Ok(Self {
            ptr,
            len,
            num_bytes,
            storage,
            shared_access_writes: true,
            _marker: PhantomData,
        })
    }

    /// Borrows a contiguous range of elements while retaining the same storage
    /// owner and access tracker. No device memory is copied.
    pub fn slice(
        &self,
        range: std::ops::Range<usize>,
    ) -> Result<DeviceBufferView<'_, T>, DriverError> {
        if range.start > range.end || range.end > self.len {
            return Err(DriverError(
                cuda_bindings::cudaError_enum_CUDA_ERROR_INVALID_VALUE,
            ));
        }
        let storage = self.storage.slice_bytes(
            allocation_size::<T>(range.start)?,
            allocation_size::<T>(range.end - range.start)?,
        )?;
        Ok(DeviceBufferView {
            storage,
            shared_access_writes: self.shared_access_writes,
            len: range.end - range.start,
            _borrow: PhantomData,
        })
    }

    /// Returns the raw `CUdeviceptr` for use in kernel argument lists.
    #[inline]
    pub fn cu_deviceptr(&self) -> CUdeviceptr {
        self.ptr
    }

    /// Number of `T` elements in the buffer.
    #[inline]

```

### Core Architecture Module: `cuda-core/src/dtype.rs`
```
/*
 * SPDX-FileCopyrightText: Copyright (c) 2026 NVIDIA CORPORATION & AFFILIATES. All rights reserved.
 * SPDX-License-Identifier: Apache-2.0
 */

//! Primitive data types for GPU tensors and kernel arguments.
//!
//! `DType` marks Rust types that can be used as tensor element types (`Tensor<T: DType>`)
//! and as scalar kernel arguments. `DTypeId` is the corresponding runtime identifier.

use half::{bf16, f16};
use std::fmt::{Debug, Display};

// ---------------------------------------------------------------------------
// GPU-specific type wrappers (no host arithmetic, storage only)
// ---------------------------------------------------------------------------

/// TensorFloat-32 format (TF32). 19-bit format with FP32 range and FP16 precision.
/// Used by Ampere+ GPUs for accelerated matrix multiplication.
#[derive(Copy, Clone, Debug, PartialEq, Default)]
#[repr(transparent)]
#[allow(non_camel_case_types)]
pub struct tf32(pub u32);

/// FP8 E4M3FN format (4-bit exponent, 3-bit mantissa, no infinity).
/// Used by Hopper+ GPUs for efficient matrix multiplication and quantized inference.
#[derive(Copy, Clone, Debug, PartialEq, Default)]
#[repr(transparent)]
#[allow(non_camel_case_types)]
pub struct f8e4m3fn(pub u8);

/// FP8 E5M2 format (5-bit exponent, 2-bit mantissa).
/// Same exponent range as FP16 with reduced precision.
/// Used by Hopper+ GPUs.
#[derive(Copy, Clone, Debug, PartialEq, Default)]
#[repr(transparent)]
#[allow(non_camel_case_types)]
pub struct f8e5m2(pub u8);

/// FP8 E8M0FNU format (8-bit exponent, unsigned, finite-only).
///
/// Used as a block scale type for scaled low-precision MMA, including NVFP4
/// inputs.
#[derive(Copy, Clone, Debug, PartialEq, Default)]
#[repr(transparent)]
#[allow(non_camel_case_types)]
pub struct f8e8m0fnu(pub u8);

/// Unsigned FP8 E5M3FNU storage (5 exponent bits, 3 fraction bits).
/// Tile IR 13.4 introduces this scale format; arithmetic support is target-dependent.
#[derive(Copy, Clone, Debug, PartialEq, Default)]
#[repr(transparent)]
#[allow(non_camel_case_types)]
pub struct f8e5m3fnu(pub u8);

/// FP4 E2M1FN format (2-bit exponent, 1-bit mantissa, finite-only).
///
/// This is a logical sub-byte Tile IR element type. It is the type consumed by
/// FP4 MMA after packed tensor data has been unpacked inside a kernel. Host
/// tensors should store model data in byte-addressable packed storage such as
/// [`f4e2m1fnx2`].
#[derive(Copy, Clone, Debug, PartialEq, Default)]
#[repr(transparent)]
#[allow(non_camel_case_types)]
pub struct f4e2m1fn(pub u8);

/// Packed pair of FP4 E2M1FN values in one byte.
///
/// This is a byte-addressable storage type for tensors that contain packed
/// `f4e2m1fn` values. A nibble is a 4-bit half-byte: the low nibble is the
/// first logical value and the high nibble is the second logical value,
/// matching the [`Self::from_nibbles`], [`Self::low`], and [`Self::high`]
/// convention.
///
/// This is not a Tile IR arithmetic element type. Kernels should explicitly
/// unpack it to logical `f4e2m1fn` tiles before using FP4 MMA operations.
#[derive(Copy, Clone, Debug, PartialEq, Default)]
#[repr(transparent)]
#[allow(non_camel_case_types)]
pub struct f4e2m1fnx2(u8);

impl f4e2m1fnx2 {
    /// Creates a packed pair from a raw byte.
    ///
    /// This preserves the byte exactly. Every `u8` bit pattern is valid packed
    /// storage for two 4-bit values, so this constructor is safe. It does not
    /// validate that the byte came from a correctly quantized model. Use
    /// [`Self::from_nibbles`] when building a pair from two logical FP4 bit
    /// patterns.
    pub const fn from_bits(bits: u8) -> Self {
        Self(bits)
    }

    /// Creates a packed pair from two raw FP4 nibble values.
    ///
    /// Each input is masked to 4 bits. `low` becomes the first logical FP4 value
    /// and `high` becomes the second logical FP4 value. Higher input bits are
    /// discarded.
    pub const fn from_nibbles(low: u8, high: u8) -> Self {
        Self((low & 0x0F) | ((high & 0x0F) << 4))
    }

    /// Returns the first logical FP4 value, stored in the low nibble.
    pub const fn low(self) -> f4e2m1fn {
        f4e2m1fn(self.0 & 0x0F)
    }

    /// Returns the second logical FP4 value, stored in the high nibble.
    pub const fn high(self) -> f4e2m1fn {
        f4e2m1fn((self.0 >> 4) & 0x0F)
    }

    /// Returns the packed byte.
    pub const fn to_bits(self) -> u8 {
        self.0
    }
}

/// 4-bit signless integer Tile IR element marker.
///
/// This is a sub-byte Tile IR type for integer pack/unpack paths. It is not the
/// NVFP4 data type, and it is not a byte-addressable host tensor element in
/// this crate. Packed host storage should use bytes.
#[derive(Copy, Clone, Debug, PartialEq, Default)]
#[repr(transparent)]
#[allow(non_camel_case_types)]
pub struct i4(pub u8);

// Every bit pattern of the underlying `u8` or `u32` is a valid value of each
// wrapper: the fields are public or reachable through a safe `from_bits`, and
// nothing is reserved. That makes them plain old data in bytemuck's sense,
// which is what lets byte storage be reinterpreted as one of them through
// `DeviceBuffer::cast_elem`, `DeviceBuffer::cast_chunks`, and
// `Tensor::reinterpret`, all bounded on `AnyBitPattern` (#1506). `bool` is
// a `DType` too but deliberately has no such impl: only `0` and `1` are
// valid, so a `bool` buffer or tensor can only come from memory written as
// `bool`.
macro_rules! impl_pod_newtype {
    ($($ty:ty),+ $(,)?) => {
        $(
            // SAFETY: `#[repr(transparent)]` over an integer, so there is no
            // padding, and every bit pattern is a valid value (see above).
            unsafe impl bytemuck::Zeroable for $ty {}
            unsafe impl bytemuck::Pod for $ty {}
        )+
    };
}

impl_pod_newtype!(tf32, f8e4m3fn, f8e5m2, f8e8m0fnu, f8e5m3fnu, f4e2m1fn, f4e2m1fnx2, i4);

/// Runtime identifier for a `DType`.
#[derive(Debug, Clone, Copy, PartialEq, Eq, Hash)]
pub enum DTypeId {
    Bool,
    U8,
    U16,
    U32,
    U64,
    I8,
    I16,
    I32,
    I64,
    F16,
    BF16,
    F32,
    TF32,
    F64,
    F8E4M3FN,
    F8E5M2,
    F8E8M0FNU,
    F8E5M3FNU,
    F4E2M1FNX2,
}

impl DTypeId {
    /// Returns the string representation of this data type.
    pub fn as_str(&self) -> &'static str {
        match self {
            DTypeId::Bool => "bool",
            DTypeId::U8 => "u8",
            DTypeId::U16 => "u16",
            DTypeId::U32 => "u32",
            DTypeId::U64 => "u64",
            DTypeId::I8 => "i8",
            DTypeId::I16 => "i16",
            DTypeId::I32 => "i32",
            DTypeId::I64 => "i64",
            DTypeId::F16 => "f16",
            DTypeId::BF16 => "bf16",
            DTypeId::F32 => "f32",
            DTypeId::TF32 => "tf32",
            DTypeId::F64 => "f64",
            DTypeId::F8E4M3FN => "f8e4m3fn",
            DTypeId::F8E5M2 => "f8e5m2",
            DTypeId::F8E8M0FNU => "f8e8m0fnu",
            DTypeId::F8E5M3FNU => "f8e5m3fnu",
            DTypeId::F4E2M1FNX2 => "f4e2m1fnx2",
        }
    }

    /// Returns the size in bytes of this data type.
    pub fn size_in_bytes(&self) -> usize {
        match self {
            DTypeId::Bool | DTypeId::U8 | DTypeId::I8 => 1,
            DTypeId::U16 | DTypeId::I16 | DTypeId::F16 | DTypeId::BF16 => 2,
            DTypeId::U32 | DTypeId::I32 | DTypeId::F32 | DTypeId::TF32 => 4,
            DTypeId::U64 | DTypeId::I64 | DTypeId::F64 => 8,
            DTypeId::F8E4M3FN
            | DTypeId::F8E5M2
            | DTypeId::F8E8M0FNU
            | DTypeId::F8E5M3FNU
            | DTypeId::F4E2M1FNX2 => 1,
        }
    }
}

impl Display for DTypeId {
    fn fmt(&self, f: &mut std::fmt::Formatter<'_>) -> std::fmt::Result {
        write!(f, "{}", self.as_str())
    }
}

/// A primitive type that can be stored in a `Tensor` or passed as a scalar kernel argument.
///
/// # Safety
///
/// Implementors promise that **every byte sequence the device can produce for
/// `Self::DTYPE` is a valid `Self`**. Host code reads device memory back as
/// `Self` without validation (a `to_host_vec` copy, a borrowed tensor's
/// elements), so an invalid bit pattern would be undefined behaviour the
/// moment it is read. For the integer and floating-point types every bit
/// pattern is valid. For `bool` the promise rests on device code storing only
/// `0` or `1`: the DSL guarantees that for the kernels it compiles, and any
/// foreign memory borrowed as a `Tensor<bool>` must uphold it too.
pub unsafe trait DType: Send + Sync + Copy + Debug + 'static {
    /// The runtime data type identifier for this scalar type.
    const DTYPE: DTypeId;
    /// Returns the zero value for this scalar type.
    fn zero() -> Self;
    /// Returns the one value for this scalar type.
    fn one() -> Self;
}

macro_rules! impl_dtype {
    ($($ty:ty => $variant:ident, $zero:expr, $one:expr),* $(,)?) => {
        $(
            // SAFETY: see the invocation below.
            unsafe impl DType for $ty {
                const DTYPE: DTypeId = DTypeId::$variant;
                fn zero() -> Self { $zero }
                fn one() -> Self { $one }
            }
        )*
    }
}

// SAFETY: every bit pattern is a valid value for each type below — the
// integers by definition, the IEEE and reduced-precision floats because NaN
// payloads and non-canonical encodings are still values, and the `repr(
// transparent)` wrappers because they are plain `u8`/`u32` — except `bool`,
// whose only valid patterns are 0 and 1; the device side guarantees those
// (see the trait's `# Safety` section).
impl_dtype!(
    bool => Bool, false, true,
    u8 => U8, 0, 1,
    u16 => U16, 0, 1,
    u32 => U32, 0, 1,
    u64 => U64, 0, 1,
    i8 => I8, 0, 1,
    i16 => I16, 0, 1,
    i32 => I32, 0, 1,
    i64 => I64, 0, 1,
    f16 => F16, f16::ZERO, f16::ONE,
    bf16 => BF16, bf16::ZERO, bf16::ONE,
    f32 => F32, 0.0, 1.0,
    tf32 => TF32, tf32(0), tf32(0x3F800000),  // IEEE 754 1.0 in f32 
```

### Core Architecture Module: `cuda-core/src/embedded.rs`
```
/*
 * SPDX-FileCopyrightText: Copyright (c) 2026 NVIDIA CORPORATION & AFFILIATES. All rights reserved.
 * SPDX-License-Identifier: Apache-2.0
 */

//! Loading CUDA modules from embedded device artifact bundles.

use crate::{Context, DriverError, Module};
use oxide_artifacts::ArtifactError;
pub use oxide_artifacts::{
    ArtifactCompileOptions, ArtifactDebugPolicy, ArtifactPayloadKind, OwnedArtifactBundle,
    COMPILE_OPTIONS_TARGET_MARKER,
};
use std::fmt;
use std::path::{Path, PathBuf};
use std::sync::Arc;

#[derive(Clone, Debug, PartialEq, Eq)]
pub struct EmbeddedModule {
    bundle: OwnedArtifactBundle,
}

impl EmbeddedModule {
    pub fn new(bundle: OwnedArtifactBundle) -> Option<Self> {
        loadable_payload(&bundle)
            .is_some()
            .then_some(Self { bundle })
    }

    pub fn name(&self) -> &str {
        &self.bundle.name
    }

    pub fn target(&self) -> &str {
        &self.bundle.target
    }

    pub fn bundle(&self) -> &OwnedArtifactBundle {
        &self.bundle
    }

    pub fn payload(&self, kind: ArtifactPayloadKind) -> Option<&[u8]> {
        self.bundle.payload(kind)
    }

    pub fn load(&self, ctx: &Arc<Context>) -> Result<Arc<Module>, EmbeddedModuleError> {
        let image =
            loadable_payload(&self.bundle).expect("EmbeddedModule always has a loadable payload");
        ctx.load_module_from_image(image)
            .map_err(EmbeddedModuleError::Driver)
    }
}

pub fn artifact_bundles_from_current_exe() -> Result<Vec<OwnedArtifactBundle>, EmbeddedModuleError>
{
    let path =
        std::env::current_exe().map_err(|source| EmbeddedModuleError::CurrentExe { source })?;
    artifact_bundles_from_binary_path(path)
}

pub fn artifact_bundles_from_binary_path(
    path: impl AsRef<Path>,
) -> Result<Vec<OwnedArtifactBundle>, EmbeddedModuleError> {
    let path = path.as_ref();
    let bytes = std::fs::read(path).map_err(|source| EmbeddedModuleError::Io {
        path: path.to_path_buf(),
        source,
    })?;
    oxide_artifacts::read_artifact_bundles_from_object_bytes(&bytes)
        .map_err(EmbeddedModuleError::Artifacts)
}

pub fn embedded_modules_from_current_exe() -> Result<Vec<EmbeddedModule>, EmbeddedModuleError> {
    Ok(artifact_bundles_from_current_exe()?
        .into_iter()
        .filter_map(EmbeddedModule::new)
        .collect())
}

pub fn load_embedded_module(
    ctx: &Arc<Context>,
    name: &str,
) -> Result<Arc<Module>, EmbeddedModuleError> {
    let module = embedded_modules_from_current_exe()?
        .into_iter()
        .find(|module| module.name() == name)
        .ok_or_else(|| EmbeddedModuleError::ModuleNotFound {
            name: name.to_string(),
        })?;
    module.load(ctx)
}

pub fn load_first_embedded_module(ctx: &Arc<Context>) -> Result<Arc<Module>, EmbeddedModuleError> {
    let module = embedded_modules_from_current_exe()?
        .into_iter()
        .next()
        .ok_or(EmbeddedModuleError::NoModules)?;
    module.load(ctx)
}

fn loadable_payload(bundle: &OwnedArtifactBundle) -> Option<&[u8]> {
    bundle
        .payload(ArtifactPayloadKind::Cubin)
        .or_else(|| bundle.payload(ArtifactPayloadKind::Ptx))
}

#[derive(Debug)]
pub enum EmbeddedModuleError {
    CurrentExe {
        source: std::io::Error,
    },
    Io {
        path: PathBuf,
        source: std::io::Error,
    },
    Artifacts(ArtifactError),
    ModuleNotFound {
        name: String,
    },
    NoModules,
    Driver(DriverError),
}

impl fmt::Display for EmbeddedModuleError {
    fn fmt(&self, f: &mut fmt::Formatter<'_>) -> fmt::Result {
        match self {
            Self::CurrentExe { source } => {
                write!(f, "failed to resolve the current executable: {source}")
            }
            Self::Io { path, source } => write!(f, "failed to read {}: {source}", path.display()),
            Self::Artifacts(error) => write!(f, "failed to read embedded artifacts: {error}"),
            Self::ModuleNotFound { name } => {
                write!(f, "embedded CUDA module '{name}' was not found")
            }
            Self::NoModules => f.write_str("no embedded CUDA modules were found"),
            Self::Driver(error) => write!(f, "failed to load embedded CUDA module: {error}"),
        }
    }
}

impl std::error::Error for EmbeddedModuleError {
    fn source(&self) -> Option<&(dyn std::error::Error + 'static)> {
        match self {
            Self::CurrentExe { source } | Self::Io { source, .. } => Some(source),
            Self::Artifacts(error) => Some(error),
            Self::Driver(error) => Some(error),
            Self::ModuleNotFound { .. } | Self::NoModules => None,
        }
    }
}

#[cfg(test)]
mod tests {
    use super::*;
    use oxide_artifacts::OwnedArtifactPayload;
    // Only the host-object tests below (gated to linux/x86_64) use these.
    #[cfg(all(target_os = "linux", target_arch = "x86_64"))]
    use oxide_artifacts::{
        build_artifact_blob, build_host_object_for_target, ArtifactBundleSpec, ArtifactPayloadSpec,
    };

    #[test]
    fn embedded_module_filters_unloadable_bundles() {
        let bundle = OwnedArtifactBundle {
            name: "demo".to_string(),
            target: "sm_90".to_string(),
            compile_options: ArtifactCompileOptions::new(),
            payloads: Vec::new(),
            entries: Vec::new(),
        };

        assert!(EmbeddedModule::new(bundle).is_none());
    }

    #[test]
    fn embedded_module_accepts_ptx_payload() {
        let bundle = OwnedArtifactBundle {
            name: "demo".to_string(),
            target: "sm_90".to_string(),
            compile_options: ArtifactCompileOptions::new(),
            payloads: vec![OwnedArtifactPayload {
                kind: ArtifactPayloadKind::Ptx,
                name: "demo.ptx".to_string(),
                bytes: b"ptx".to_vec(),
            }],
            entries: Vec::new(),
        };

        let module = EmbeddedModule::new(bundle).unwrap();
        assert_eq!(module.name(), "demo");
        assert_eq!(module.payload(ArtifactPayloadKind::Ptx), Some(&b"ptx"[..]));
    }

    #[test]
    fn embedded_module_accepts_cubin_payload() {
        let bundle = OwnedArtifactBundle {
            name: "demo".to_string(),
            target: "sm_90".to_string(),
            compile_options: ArtifactCompileOptions::new(),
            payloads: vec![OwnedArtifactPayload {
                kind: ArtifactPayloadKind::Cubin,
                name: "demo.cubin".to_string(),
                bytes: b"cubin".to_vec(),
            }],
            entries: Vec::new(),
        };

        let module = EmbeddedModule::new(bundle).unwrap();
        assert_eq!(module.name(), "demo");
        assert_eq!(
            module.payload(ArtifactPayloadKind::Cubin),
            Some(&b"cubin"[..])
        );
    }

    #[cfg(all(target_os = "linux", target_arch = "x86_64"))]
    #[test]
    fn artifact_bundles_from_binary_path_reads_linked_executable() {
        let temp_dir = unique_temp_dir("cuda-core-embedded-artifacts");
        std::fs::create_dir_all(&temp_dir).unwrap();

        let source_path = temp_dir.join("main.rs");
        let object_path = temp_dir.join("artifact.o");
        let exe_path = temp_dir.join("host");

        let blob = build_artifact_blob(&ArtifactBundleSpec::new("linked", "sm_90").with_payload(
            ArtifactPayloadSpec::new(ArtifactPayloadKind::Ptx, "linked.ptx", b"ptx"),
        ))
        .unwrap();
        // Mirror production: the backend always defines a link-anchor
        // symbol in the artifact object. The linked-executable round trip
        // must keep working with that symbol present.
        // `reserved_oxide_symbols::artifact_anchor_symbol("linked", "0.0.0")`,
        // precomputed: that crate is cuda-oxide-internal and not a
        // dependency here. Format: prefix + sanitized(name) + '_' +
        // sanitized(version), non-alphanumerics mapped to '_'.
        let anchor = "cuda_oxide_artifact_anchor_246e25db_linked_0_0_0".to_string();
        let object =
            build_host_object_for_target(&blob, "x86_64-unknown-linux-gnu", Some(anchor.as_str()))
                .unwrap();
        std::fs::write(&source_path, "fn main() {}\n").unwrap();
        std::fs::write(&object_path, object).unwrap();

        let rustc = std::env::var_os("RUSTC").unwrap_or_else(|| "rustc".into());
        let output = std::process::Command::new(rustc)
            .arg(&source_path)
            .arg("-C")
            .arg(format!("link-arg={}", object_path.display()))
            .arg("-o")
            .arg(&exe_path)
            .output()
            .unwrap();

        if !output.status.success() {
            panic!(
                "failed to link artifact test executable\nstdout:\n{}\nstderr:\n{}",
                String::from_utf8_lossy(&output.stdout),
                String::from_utf8_lossy(&output.stderr)
            );
        }

        let bundles = artifact_bundles_from_binary_path(&exe_path).unwrap();
        assert_eq!(bundles.len(), 1);
        assert_eq!(bundles[0].name, "linked");
        assert_eq!(
            bundles[0].payload(ArtifactPayloadKind::Ptx),
            Some(&b"ptx"[..])
        );

        let _ = std::fs::remove_dir_all(temp_dir);
    }

    #[cfg(all(target_os = "linux", target_arch = "x86_64"))]
    fn unique_temp_dir(name: &str) -> PathBuf {
        let nanos = std::time::SystemTime::now()
            .duration_since(std::time::UNIX_EPOCH)
            .unwrap()
            .as_nanos();
        std::env::temp_dir().join(format!("{name}-{}-{nanos}", std::process::id()))
    }
}

```


### D2: Asynchronous State & Concurrency
- Analyzed concurrency guarantees, async pipelines, and event handling from PR resolutions and commit changes.

### D3: Error Boundaries, Recovery & Rollbacks
- Exception handling patterns and defect resolutions extracted from closed production bug issues:
- **Issue #1974** (2026-12-18): **fix(mir-transforms): order loops by region and scale prep rounds**
  *Symptoms*: ## What This PR Does  Orders `LoopInfo` queries by region block position rather than pointer-hash order, scales range-loop normalization by loop count, and invalidates stale dominance caches after loop unrolling:  1. **Region-Ordered `LoopInfo` with `O(loop)` Ranked Exit Queries (`mir-transforms`)** 2. **Loop-Scaled `for`-Range Normalization & Post-Unroll `DomInfo` Invalidation (`mir-transforms`)**  ---  ### 1. Why Loop Order Flipped and 9+ `for` Loops Failed to Auto-Unroll  `LoopInfo::compute` previously iterated `FxHashMap` / `FxHashSet` containers keyed by `Ptr<BasicBlock>`, making loop IDs depend on arena indices from earlier functions in the module. Separately, `normalize_candidate_range_loops` ran at most `8` rounds per function (simplifying one `match iter.next()` range loop per round), so a kernel with 9+ sibling `for i in 0..4` loops indexing one local `[u32; 4]` left loop #9 unnormalized and blocked array promotion for all 9 loops.  ```text BEFORE (10 sibling `for i in 0..4` loops on one local `[u32; 4]`, sm_120a):   LoopInfo       -> FxHashMap arena-index order (swaps sibling unroll order)   Range prep     -> fixed 8 rounds/fn -> loop 9 left as `match iter.next()`   Emitted PTX    -> 0/10 unrolled, 16 B stack frame, 33 branches  AFTER:   LoopInfo       -> top-to-bottom region order + cached block ranks for O(loop) exit queries   Range prep     -> 8 * initial_loop_count rounds, refreshing LoopInfo after simplify_cfg   Emitted PTX    -> 10/10 unrolled, 0 B stack fram

- **Issue #1973** (2026-12-18): **[BUG]: `LoopInfo` order follows `FxHashMap` arena keys, and `auto_unroll` normalizes at most eight loops**
  *Symptoms*: ### Description Two order dependencies in loop handling (`cuda-oxide/crates/mir-transforms`):  1. `LoopInfo::compute` (`src/analyses/loop_info.rs`) builds `loops()` by iterating an `FxHashMap<Ptr<BasicBlock>, _>` of latches by header, and `exiting_blocks()` iterates an `FxHashSet`. Loop IDs and the exiting-block order therefore follow the arena indices of the block pointers, which change when unrelated code earlier in the module changes (see #1969). 2. `normalize_candidate_range_loops` (`src/auto_unroll.rs`) runs at most 8 rounds, and a round ends after changing one loop. A function with more candidate loops than that leaves some unnormalized, and which ones depends on the order from (1).  ### Error / actual behavior - Nine sibling `0..4` range loops that index one local `[u32; 4]` stay rolled: some exit tests are never normalized, the remaining runtime index blocks promotion of the shared array, and all nine loops remain. - Relinking two loop headers (same blocks, same arena indices, different region order) leaves `loops()` in the same order.  In a real crate (205 kernels, sm_121a), shifted arena indices made one attention kernel unroll equal-size sibling loops in different rounds, which swapped two 192-block runs of its emitted code and changed its SASS; other kernels normalized different loop subsets.  ### Expected behavior Loop analysis follows region order, and every candidate loop gets normalized, so results depend neither on arena indices nor on a fixed round limit.  #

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

### Incident Patch 1: `9276b04a` (2026-12-18)
**Commit Message**: fix(collector): add device roots in an order independent of -C metadata (#1970)

## What This PR Does

Collects and sorts device entry roots before naming or enqueuing them so
`-C metadata` changes (such as building in a different target folder)
cannot reorder the device module or change export names:

1. **Deterministic Kernel & Device Root Staging (`rustc-codegen-cuda`)**
2. **Metadata-Independent Structural Tie-Breaking
(`rustc-codegen-cuda`)**

---

### 1. Why `-C metadata` Previously Changed Generated Code

`collect_device_functions` previously added `#[kernel]`,
`#[device(export)]`, and standalone `#[device]` roots to its worklist in
`cgu.items()` order. Because `rustc` orders `cgu.items()` by
`DefPathHash` (which hashes `-C metadata`), changing the target
directory reshuffled the module's function order and shifted Pliron
arena IDs seen by later passes.

```text
BEFORE (-Cmetadata=a vs -Cmetadata=b):
  cgu.items() [DefPathHash order] -> compute_export_name -> add_root
  metadata=a: [gamma, alpha, beta, delta]
  metadata=b: [gamma, beta, delta, alpha]

AFTER:
  cgu.items() -> stage roots -> sort deterministically -> compute_export_name -> add_root
  metadata=a: [alpha, beta, 

**File**: `cuda-oxide/crates/rustc-codegen-cuda/src/collector.rs` (modified, +469/-39)
```diff
@@ -135,8 +135,8 @@ use rustc_middle::mir::{
 };
 use rustc_middle::mono::{CodegenUnit, MonoItem};
 use rustc_middle::ty::{
-    GenericArgsRef, Instance, InstanceKind, ShimKind, Ty, TyCtxt, TyKind, TypeVisitableExt,
-    TypingEnv,
+    GenericArgKind, GenericArgsRef, Instance, InstanceKind, ShimKind, Ty, TyCtxt, TyKind,
+    TypeVisitableExt, TypingEnv,
 };
 use rustc_span::Span;
 use std::collections::{HashMap, HashSet, VecDeque};
@@ -1235,6 +1235,7 @@ pub fn collect_device_functions<'tcx>(
         })
     });
 
+    let mut kernel_roots = Vec::new();
     // Find all kernel entry points. `#[tile_export]` metadata functions are
     // host-only (their descriptions were read above) and never device code;
     // the prefix cannot match a kernel, but say so here rather than rely on it.
@@ -1290,11 +1291,39 @@ pub fn collect_device_functions<'tcx>(
                     eprintln!("[collector] Found kernel: {} -> {}", name, export_name);
                 }
 
-                collector.add_root(*instance, true, export_name);
+                let fqdn = collector.fqdn(*instance);
+                let structural_key = structural_instance_key(tcx, *instance);
+                kernel_roots.push(PendingKernelRoot {
+                    base_name,
+                    fqdn,
+                    structural_key,
+                    export_name,
+                    symbol: tcx.symbol_name(*instance).name,
+                    instance: *instance,
+                });
             }
         }
     }
 
+    // CGU iteration order can change with -C metadata. Seed the worklist in
+    // name order so those changes don't reorder the device module. Sort by
+    // base name, then by the path with its generic arguments: a generic
+    // kernel's export name ends in a type hash, which itself changes with
+    // -C metadata. When display paths tie (for example, local closures in a
+    // generic helper only print their span), break ties with a structural
+    // key that walks parent substitutions without crate metadata hashes.
+    kernel_roots.sort_unstable_by(|a, b| {
+        (&a.base_name, &a.fqdn, &a.structural_key, a.symbol).cmp(&(
+            &b.base_name,
+            &b.fqdn,
+            &b.structural_key,
+            b.symbol,
+        ))
+    });
+    for root in kernel_roots {
+        collector.add_root(root.instance, true, root.export_name);
+    }
+
     let has_kernels = !collector.worklist.is_empty();
 
     // `#[tile_export]` implementations are roots whether or not the crate has
@@ -1319,6 +1348,10 @@ pub fn collect_device_functions<'tcx>(
                 {
                     continue;
                 }
+                found = true;
+                if collector.is_seen(*instance) {
+                    continue;
+                }
                 let name = collector.fqdn(*instance);
                 let export_name = collector.compute_export_name(&name, *instance);
                 if verbose {
@@ -1328,7 +1361,6 @@ pub fn collect_device_functions<'tcx>(
                     );
                 }
                 collector.add_root(*instance, false, export_name);
-                found = true;
             }
         }
         if !found {
@@ -1351,44 +1383,61 @@ pub fn collect_device_functions<'tcx>(
     // `.visible .func` definitions alongside kernels. Tile export implementations
     // were rooted above and are skipped here so their export names are not
     // computed twice.
-    {
-        for cgu in cgus {
-            for (item, _data) in cgu.items() {
-                if let MonoItem::Fn(instance) = item
-                    // Host-only metadata, never device code (see the kernel scan).
-                    && !is_tile_export_meta_symbol(&tcx.def_path_str(instance.def_id()))
-                    && is_device_function(tcx, instance.def_id())
-                    && is_fully_monomorphized(tcx, *instance)
-                    && !collector.is_seen(*instance)
-                {
-                    let raw_name = tcx.def_path_str(instance.def_id());
+    let mut device_roots = Vec::new();
+    for cgu in cgus {
+        for (item, _data) in cgu.items() {
+            if let MonoItem::Fn(instance) = item
+                // Host-only metadata, never device code (see the kernel scan).
+                && !is_tile_export_meta_symbol(&tcx.def_path_str(instance.def_id()))
+                && is_device_function(tcx, instance.def_id())
+                && is_fully_monomorphized(tcx, *instance)
+                && !collector.is_seen(*instance)
+            {
+                let raw_name = tcx.def_path_str(instance.def_id());
 
-                    // Skip closures inside device functions
-                    if raw_name.contains("{closure") || raw_name.contains("::closure") {
-                        continue;
-                    }
-                    if has_kernels && !is_exported_device_symbol(&raw_name) {
-                        continue;
-                    }
+                
```

---

### Incident Patch 2: `42786cc8` (2026-12-18)
**Commit Message**: fix(mir-transforms): order loops by region and scale prep rounds (#1974)

## What This PR Does

Orders `LoopInfo` queries by region block position rather than
pointer-hash order, scales range-loop normalization by loop count, and
invalidates stale dominance caches after loop unrolling:

1. **Region-Ordered `LoopInfo` with `O(loop)` Ranked Exit Queries
(`mir-transforms`)**
2. **Loop-Scaled `for`-Range Normalization & Post-Unroll `DomInfo`
Invalidation (`mir-transforms`)**

---

### 1. Why Loop Order Flipped and 9+ `for` Loops Failed to Auto-Unroll

`LoopInfo::compute` previously iterated `FxHashMap` / `FxHashSet`
containers keyed by `Ptr<BasicBlock>`, making loop IDs depend on arena
indices from earlier functions in the module. Separately,
`normalize_candidate_range_loops` ran at most `8` rounds per function
(simplifying one `match iter.next()` range loop per round), so a kernel
with 9+ sibling `for i in 0..4` loops indexing one local `[u32; 4]` left
loop #9 unnormalized and blocked array promotion for all 9 loops.

```text
BEFORE (10 sibling `for i in 0..4` loops on one local `[u32; 4]`, sm_120a):
  LoopInfo       -> FxHashMap arena-index order (swaps sibling unroll order)
  Range 

**File**: `cuda-oxide/crates/mir-transforms/src/analyses/loop_info.rs` (modified, +57/-12)
```diff
@@ -70,11 +70,19 @@ pub struct Loop {
 
 /// Every loop found in a region, plus how they nest (the loop-nesting forest)
 /// and, for each block, which loop most tightly encloses it.
+///
+/// This is a point-in-time snapshot of `region`; adding, deleting, or relinking
+/// blocks invalidates it and requires recomputing [`LoopInfo::compute`].
 #[derive(Debug, Default)]
 pub struct LoopInfo {
+    /// Natural loops in the order their headers appear in `region`.
     loops: Vec<Loop>,
+    /// Indices into `loops` for outermost loops (those with `parent == None`).
     top_level: Vec<LoopId>,
+    /// Map from each loop-member block to the smallest loop containing it.
     innermost: FxHashMap<Ptr<BasicBlock>, LoopId>,
+    /// Zero-based position of each block in `region` when [`LoopInfo::compute`] ran.
+    block_rank: FxHashMap<Ptr<BasicBlock>, usize>,
 }
 
 impl LoopInfo {
@@ -93,6 +101,12 @@ impl LoopInfo {
         let mut latches_by_header: FxHashMap<Ptr<BasicBlock>, Vec<Ptr<BasicBlock>>> =
             FxHashMap::default();
         let all_blocks: Vec<Ptr<BasicBlock>> = region.nodes(ctx).collect();
+        let block_rank: FxHashMap<Ptr<BasicBlock>, usize> = all_blocks
+            .iter()
+            .copied()
+            .enumerate()
+            .map(|(rank, block)| (block, rank))
+            .collect();
         for &block in &all_blocks {
             for succ in region.successors(ctx, &block) {
                 if dom.dominates(&succ, &block) {
@@ -105,8 +119,13 @@ impl LoopInfo {
         //    that can reach a latch without going through the header. We find it
         //    by walking the CFG *backwards* from the latches (block -> its
         //    predecessors), stopping at the header, which we never step past.
+        //    Visit headers in region order so loop IDs are independent of
+        //    the arena indices used to hash block pointers.
         let mut loops: Vec<Loop> = Vec::with_capacity(latches_by_header.len());
-        for (header, latches) in latches_by_header {
+        for header in all_blocks {
+            let Some(latches) = latches_by_header.remove(&header) else {
+                continue;
+            };
             let mut blocks: FxHashSet<Ptr<BasicBlock>> = FxHashSet::default();
             blocks.insert(header);
             let mut worklist: Vec<Ptr<BasicBlock>> = Vec::new();
@@ -171,14 +190,23 @@ impl LoopInfo {
             loops,
             top_level,
             innermost,
+            block_rank,
         }
     }
 
-    /// Every loop that was found, at any nesting depth.
+    /// Every loop at any nesting depth, in the order its header appears
+    /// in the region.
     pub fn loops(&self) -> &[Loop] {
         &self.loops
     }
 
+    /// Every block belonging to loop `id`, ordered by its position in the region.
+    pub fn ordered_blocks(&self, id: LoopId) -> Vec<Ptr<BasicBlock>> {
+        let mut blocks: Vec<Ptr<BasicBlock>> = self.loops[id].blocks.iter().copied().collect();
+        blocks.sort_unstable_by_key(|b| self.block_rank.get(b).copied().unwrap_or(usize::MAX));
+        blocks
+    }
+
     /// The outermost loops (the ones not nested inside any other loop).
     pub fn top_level(&self) -> &[LoopId] {
         &self.top_level
@@ -227,45 +255,62 @@ impl LoopInfo {
 
     /// The **exiting blocks**: blocks inside the loop that can branch to a block
     /// outside it. These are the places the loop can leave from (in a `while`
-    /// loop, the header, because its test can branch out).
+    /// loop, the header, because its test can branch out). Returned in region order.
     pub fn exiting_blocks(
         &self,
         ctx: &Context,
         region: Ptr<Region>,
         id: LoopId,
     ) -> Vec<Ptr<BasicBlock>> {
         let l = &self.loops[id];
-        l.blocks
+        let mut exiting: Vec<Ptr<BasicBlock>> = l
+            .blocks
             .iter()
             .copied()
-            .filter(|&b| {
+            .filter(|b| {
                 region
-                    .successors(ctx, &b)
+                    .successors(ctx, b)
                     .iter()
                     .any(|s| !l.blocks.contains(s))
             })
-            .collect()
+            .collect();
+        if exiting.iter().all(|b| self.block_rank.contains_key(b)) {
+            exiting.sort_unstable_by_key(|b| self.block_rank[b]);
+            exiting
+        } else {
+            let exiting_set: FxHashSet<Ptr<BasicBlock>> = exiting.into_iter().collect();
+            region
+                .nodes(ctx)
+                .filter(|b| exiting_set.contains(b))
+                .collect()
+        }
     }
 
     /// The **exit blocks**: blocks outside the loop that the loop branches to.
     /// These are where control lands after leaving the loop. (Exiting blocks are
     /// the inside ends of those branches; exit blocks are the outside ends.)
+    /// Each target appears once, in region order.
     pub fn exit_blocks(
         &self,
    
```

**File**: `cuda-oxide/crates/mir-transforms/src/auto_unroll.rs` (modified, +8/-3)
```diff
@@ -154,8 +154,12 @@ pub(crate) fn normalize_candidate_range_loops(
     changed: &mut bool,
 ) -> Result<()> {
     let region = func_op.deref(ctx).get_region(0);
-    for _ in 0..8 {
-        let info = compute_loop_info(module, region, ctx)?;
+    let mut info = compute_loop_info(module, region, ctx)?;
+    // A CFG rewrite ends the round, and a checked range step can take a
+    // separate round before its exit test can be threaded. Allow eight
+    // rounds per original loop so siblings don't share a fixed limit.
+    let max_rounds = info.loops().len().saturating_mul(8);
+    for _ in 0..max_rounds {
         let mut order: Vec<usize> = (0..info.loops().len()).collect();
         order.sort_by_key(|&id| info.loops()[id].blocks.len());
         let mut step_changed = false;
@@ -175,7 +179,7 @@ pub(crate) fn normalize_candidate_range_loops(
                 step_changed = true;
                 break;
             }
-            if fold_branches_to_unreachable(ctx, &info.loops()[loop_id].blocks) {
+            if fold_branches_to_unreachable(ctx, &info.ordered_blocks(loop_id)) {
                 step_changed = true;
                 break;
             }
@@ -186,6 +190,7 @@ pub(crate) fn normalize_candidate_range_loops(
         *function_changed = true;
         *changed = true;
         simplify_cfg(func_op, ctx)?;
+        info = compute_loop_info(module, region, ctx)?;
     }
     Ok(())
 }
```

**File**: `cuda-oxide/crates/mir-transforms/src/canonicalize.rs` (modified, +1/-4)
```diff
@@ -128,10 +128,7 @@ fn is_unreachable_block(ctx: &Context, block: Ptr<BasicBlock>) -> bool {
 /// enough to make partial unrolling decline the loop. `mir.unreachable` lowers
 /// to LLVM `unreachable`, so taking that arm is undefined behavior and the
 /// branch always goes the other way; LLVM folds the same branch later.
-pub(crate) fn fold_branches_to_unreachable(
-    ctx: &mut Context,
-    blocks: &FxHashSet<Ptr<BasicBlock>>,
-) -> bool {
+pub(crate) fn fold_branches_to_unreachable(ctx: &mut Context, blocks: &[Ptr<BasicBlock>]) -> bool {
     let mut folds = Vec::new();
     for &block in blocks {
         let Some(term) = block.deref(ctx).get_terminator(ctx) else {
```

**File**: `cuda-oxide/crates/mir-transforms/src/unroll.rs` (modified, +16/-11)
```diff
@@ -80,7 +80,7 @@ use pliron::operation::Operation;
 use pliron::opts::constants::sccp::sccp;
 use pliron::opts::dce::{SideEffects, dce};
 use pliron::opts::simplify_cfg::simplify_cfg;
-use pliron::pass::AnalysisManager;
+use pliron::pass::{AnalysisManager, PassResult};
 use pliron::region::Region;
 use pliron::result::Result;
 use pliron::r#type::{TypeHandle, Typed, TypedHandle};
@@ -266,13 +266,9 @@ fn check_clone_budget(
 pub fn unroll_annotated_loops(
     module: Ptr<Operation>,
     ctx: &mut Context,
-    // The caller threads in the manager mem2reg used. We deliberately do not use
-    // it: the CFG-normalization step below changes block structure, which would
-    // stale that manager's cached dominator trees. We build a fresh manager
-    // afterwards instead. (Kept in the signature to match pliron's pass shape.)
-    _analyses: &mut AnalysisManager,
+    analyses: &mut AnalysisManager,
 ) -> Result<Vec<HintWarning>> {
-    unroll_hinted_loops(module, ctx, false)
+    unroll_hinted_loops(module, ctx, analyses, false)
 }
 
 /// [`unroll_annotated_loops`], plus constant-trip loops whose unrolling promotes
@@ -286,9 +282,9 @@ pub fn unroll_annotated_loops(
 pub fn unroll_annotated_and_automatic_loops(
     module: Ptr<Operation>,
     ctx: &mut Context,
-    _analyses: &mut AnalysisManager,
+    analyses: &mut AnalysisManager,
 ) -> Result<Vec<HintWarning>> {
-    unroll_hinted_loops(module, ctx, true)
+    unroll_hinted_loops(module, ctx, analyses, true)
 }
 
 /// Push `warning`, unless it is about an automatic hint: nobody asked for that
@@ -306,6 +302,7 @@ fn report(warnings: &mut Vec<HintWarning>, automatic: bool, warning: HintWarning
 fn unroll_hinted_loops(
     module: Ptr<Operation>,
     ctx: &mut Context,
+    analyses: &mut AnalysisManager,
     allow_auto: bool,
 ) -> Result<Vec<HintWarning>> {
     // Nothing annotated or eligible => leave every function byte-for-byte untouched.
@@ -335,7 +332,10 @@ fn unroll_hinted_loops(
         // Normalize only the candidate function. The marker call often gets its
         // own MIR block; `simplify_cfg` merges that block back into the loop body
         // without changing unrelated functions in the module.
-        simplify_cfg(func_op, ctx)?;
+        if simplify_cfg(func_op, ctx)? == IRStatus::Changed {
+            function_changed = true;
+            changed = true;
+        }
 
         // Fold constant expressions before reading any trip count. A bound
         // written `N / 8` with a const generic `N` arrives as a `mir.div` of
@@ -500,7 +500,7 @@ fn unroll_hinted_loops(
             // runs after the range `for` rewrite, which matches that branch,
             // and `continue` recomputes `LoopInfo` so the exit check below
             // never sees the folded branch.
-            if fold_branches_to_unreachable(ctx, &info.loops()[loop_id].blocks) {
+            if fold_branches_to_unreachable(ctx, &info.ordered_blocks(loop_id)) {
                 function_changed = true;
                 changed = true;
                 continue;
@@ -648,6 +648,11 @@ fn unroll_hinted_loops(
     }
 
     if changed {
+        // Invalidate cached dominance/CFG analyses on the shared manager so
+        // downstream post-unroll passes never read pre-unroll block trees.
+        let mut pass_res = PassResult::default();
+        pass_res.ir_changed = IRStatus::Changed;
+        analyses.retain_preserved(&pass_res);
         // The input was verified before this pass, so a failure here is a bug in
         // the unroller. Verify after cleanup, when unreachable original loop
         // blocks are gone and the dominator-based verifier sees the final CFG.
```

**File**: `cuda-oxide/crates/mir-transforms/tests/auto_unroll.rs` (modified, +76/-1)
```diff
@@ -8,7 +8,10 @@
 
 mod common;
 
-use common::{block, cond_br, func, goto, i1, iconst, mir_ctx, ret, u32t};
+use common::{
+    RangeBound, RangeForShape, append_range_for_loop, block, cond_br, func, goto, i1, iconst,
+    mir_ctx, ret, u32t,
+};
 use dialect_mir::ops::{
     MirAddOp, MirAllocaOp, MirArrayElementAddrOp, MirBitXorOp, MirLoadOp, MirLtOp,
     MirNoUnrollHintOp, MirNotOp, MirStoreOp, MirUnrollHintOp,
@@ -273,6 +276,78 @@ fn a_counter_indexed_small_array_loop_is_unrolled() {
     );
 }
 
+/// All nine range loops index one array. Until every iterator exit test
+/// is normalized, the remaining runtime index prevents promotion for all nine.
+#[test]
+fn nine_sibling_range_loops_unroll_together() {
+    let mut ctx = mir_ctx();
+    let ty = u32t(&mut ctx);
+    let array = MirArrayType::get(&mut ctx, ty.into(), 4);
+    let array_ptr = MirPtrType::get_generic(&mut ctx, array.into(), true);
+    let elem_ptr = MirPtrType::get_generic(&mut ctx, ty.into(), true);
+    let (module, region) = func(&mut ctx, vec![], vec![]);
+    let mut entry = block(&mut ctx, region, vec![]);
+    let arr = append!(&mut ctx, entry, MirAllocaOp, vec![array_ptr.into()], vec![]);
+    let shape = RangeForShape::new(RangeBound::Const(0), RangeBound::Const(4));
+    for _ in 0..9 {
+        let (body, exit, _, i) = append_range_for_loop(&mut ctx, ty, shape, region, entry);
+        let term = body.deref(&ctx).get_terminator(&ctx).unwrap();
+        let addr = Operation::new(
+            &mut ctx,
+            MirArrayElementAddrOp::get_concrete_op_info(),
+            vec![elem_ptr.into()],
+            vec![arr, i],
+            vec![],
+            0,
+        );
+        addr.insert_before(&ctx, term);
+        let ptr = addr.deref(&ctx).get_result(0);
+        Operation::new(
+            &mut ctx,
+            MirStoreOp::get_concrete_op_info(),
+            vec![],
+            vec![ptr, i],
+            vec![],
+            0,
+        )
+        .insert_before(&ctx, term);
+        entry = exit;
+    }
+    ret(&mut ctx, entry);
+    assert_eq!(loop_count(&ctx, region), 9);
+    let mut analyses = AnalysisManager::default();
+    // Seed a pre-unroll DomInfo entry on the shared manager so unrolling must
+    // invalidate it rather than leaving a stale block tree behind.
+    let _ = analyses.get_analysis_mut::<pliron::graph::dominance::DomInfo>(module, &ctx);
+    let warnings = unroll_annotated_and_automatic_loops(module, &mut ctx, &mut analyses).unwrap();
+    assert!(warnings.is_empty());
+    assert_eq!(loop_count(&ctx, region), 0);
+    assert!(
+        analyses
+            .try_get_analysis::<pliron::graph::dominance::DomInfo>(module)
+            .is_none(),
+        "unrolling must invalidate cached dominance after mutating the CFG"
+    );
+    for block in region.deref(&ctx).iter(&ctx) {
+        for op in block.deref(&ctx).iter(&ctx) {
+            if Operation::get_op::<MirArrayElementAddrOp>(op, &ctx).is_some() {
+                let idx_def = op
+                    .deref(&ctx)
+                    .get_operand(1)
+                    .defining_op()
+                    .expect("unrolled array index must have a defining op");
+                assert!(
+                    Operation::get_op::<dialect_mir::ops::MirConstantOp>(idx_def, &ctx).is_some(),
+                    "every unrolled array projection index must fold to a constant"
+                );
+            }
+        }
+    }
+    let second = unroll_annotated_and_automatic_loops(module, &mut ctx, &mut analyses).unwrap();
+    assert!(second.is_empty());
+    assert_eq!(loop_count(&ctx, region), 0);
+}
+
 /// Runtime trip counts stay rolled silently.
 #[test]
 fn a_runtime_trip_count_stays_rolled_without_a_warning() {
```

**File**: `cuda-oxide/crates/mir-transforms/tests/common/mod.rs` (modified, +27/-15)
```diff
@@ -1717,6 +1717,32 @@ pub fn range_for_loop(
     ty: TypedHandle<IntegerType>,
     shape: RangeForShape,
 ) -> RangeForLoop {
+    let params: Vec<TypeHandle> = [shape.start, shape.end]
+        .iter()
+        .filter(|bound| matches!(bound, RangeBound::Param))
+        .map(|_| ty.into())
+        .collect();
+    let (module, region) = func(ctx, params.clone(), vec![ty.into()]);
+
+    let entry = block(ctx, region, params);
+    let (body, exit, result, _) = append_range_for_loop(ctx, ty, shape, region, entry);
+    ret_values(ctx, exit, vec![result]);
+    RangeForLoop {
+        module,
+        region,
+        body,
+    }
+}
+
+/// Append a range loop starting in `entry`, leaving the exit unterminated
+/// so another loop can follow. Return the body, exit, result and counter.
+pub fn append_range_for_loop(
+    ctx: &mut Context,
+    ty: TypedHandle<IntegerType>,
+    shape: RangeForShape,
+    region: Ptr<Region>,
+    entry: Ptr<BasicBlock>,
+) -> (Ptr<BasicBlock>, Ptr<BasicBlock>, Value, Value) {
     let i1 = i1(ctx);
     let u64t = IntegerType::get(ctx, 64, Signedness::Unsigned);
     let i64t = IntegerType::get(ctx, 64, Signedness::Signed);
@@ -1730,14 +1756,6 @@ pub fn range_for_loop(
             EnumVariant::new("Some".to_string(), vec![ty.into()]),
         ],
     );
-    let params: Vec<TypeHandle> = [shape.start, shape.end]
-        .iter()
-        .filter(|bound| matches!(bound, RangeBound::Param))
-        .map(|_| ty.into())
-        .collect();
-    let (module, region) = func(ctx, params.clone(), vec![ty.into()]);
-
-    let entry = block(ctx, region, params);
     let header = block(ctx, region, vec![ty.into(), ty.into()]); // (acc, i)
     let some = block(ctx, region, vec![]);
     let none = block(ctx, region, vec![]);
@@ -2012,11 +2030,5 @@ pub fn range_for_loop(
             next
         );
     }
-    ret_values(ctx, exit, vec![result]);
-
-    RangeForLoop {
-        module,
-        region,
-        body,
-    }
+    (body, exit, result, i)
 }
```

**File**: `cuda-oxide/crates/mir-transforms/tests/loop_info.rs` (modified, +42/-12)
```diff
@@ -11,7 +11,7 @@ mod common;
 
 use common::{
     block, counted_loop, early_exit_counted_loop, empty_func, mir_ctx, multi_latch_counted_loop,
-    multiple_exit_counted_loop, ret,
+    multiple_exit_counted_loop, nested_counted_loop, ret,
 };
 use mir_transforms::analyses::loop_info::LoopInfo;
 use pliron::graph::dominance::DomInfo;
@@ -33,6 +33,29 @@ fn finds_no_loop_in_a_straight_line_function() {
     assert_eq!(info.loops().len(), 0);
 }
 
+/// Relinking the same headers changes their region order without changing
+/// their arena indices, back-edges or nesting.
+#[test]
+fn loops_follow_header_order_in_the_region() {
+    let mut ctx = mir_ctx();
+    let lp = nested_counted_loop(&mut ctx, 4, 2);
+    for (first, second, outer_idx, inner_idx) in [
+        (lp.inner_header, lp.outer_header, 1usize, 0usize),
+        (lp.outer_header, lp.inner_header, 0usize, 1usize),
+    ] {
+        first.unlink(&ctx);
+        first.insert_before(&ctx, second);
+        let mut dom = DomInfo::default();
+        let info = LoopInfo::compute(&ctx, lp.region, dom.get_dom_tree(&ctx, lp.region));
+        let headers: Vec<_> = info.loops().iter().map(|lp| lp.header).collect();
+        assert_eq!(headers, [first, second]);
+        assert_eq!(info.top_level(), &[outer_idx]);
+        assert_eq!(info.loops()[outer_idx].parent, None);
+        assert_eq!(info.loops()[outer_idx].children, vec![inner_idx]);
+        assert_eq!(info.loops()[inner_idx].parent, Some(outer_idx));
+    }
+}
+
 /// The canonical counted loop: one natural loop, header + latch, with the
 /// preheader / exit / exiting blocks we built around it.
 #[test]
@@ -72,6 +95,7 @@ fn finds_a_single_counted_loop() {
     assert_eq!(info.innermost_loop(lp.preheader), None);
 }
 
+/// Both `continue` edges targeting the same header are recorded as latches of one loop.
 #[test]
 fn finds_both_continue_back_edges_as_latches() {
     let mut ctx = mir_ctx();
@@ -93,6 +117,7 @@ fn finds_both_continue_back_edges_as_latches() {
     assert_eq!(info.exit_blocks(&ctx, lp.region, id), vec![lp.exit]);
 }
 
+/// Both the header guard and an internal `break` block are reported as exiting blocks.
 #[test]
 fn reports_header_and_early_break_as_exiting_blocks() {
     let mut ctx = mir_ctx();
@@ -115,10 +140,18 @@ fn reports_header_and_early_break_as_exiting_blocks() {
     assert_eq!(info.exit_blocks(&ctx, lp.region, id), vec![lp.exit]);
 }
 
+/// Exiting blocks inside the loop and exit targets outside the loop both
+/// follow their current region order rather than block allocation order.
 #[test]
 fn reports_all_early_exit_targets() {
     let mut ctx = mir_ctx();
     let lp = multiple_exit_counted_loop(&mut ctx, 4);
+    // Relink both an exiting block inside the loop and an exit target outside
+    // the loop so neither matches its original arena allocation order.
+    lp.check_b.unlink(&ctx);
+    lp.check_b.insert_before(&ctx, lp.check_a);
+    lp.exit_a.unlink(&ctx);
+    lp.exit_a.insert_before(&ctx, lp.normal_exit);
 
     let mut dom = DomInfo::default();
     let info = {
@@ -130,15 +163,12 @@ fn reports_all_early_exit_targets() {
     let l = &info.loops()[id];
     assert_eq!(l.latches, vec![lp.latch]);
 
-    let exiting = info.exiting_blocks(&ctx, lp.region, id);
-    assert_eq!(exiting.len(), 3);
-    assert!(exiting.contains(&lp.header));
-    assert!(exiting.contains(&lp.check_a));
-    assert!(exiting.contains(&lp.check_b));
-
-    let exits = info.exit_blocks(&ctx, lp.region, id);
-    assert_eq!(exits.len(), 3);
-    assert!(exits.contains(&lp.normal_exit));
-    assert!(exits.contains(&lp.exit_a));
-    assert!(exits.contains(&lp.exit_b));
+    assert_eq!(
+        info.exiting_blocks(&ctx, lp.region, id),
+        [lp.header, lp.check_b, lp.check_a]
+    );
+    assert_eq!(
+        info.exit_blocks(&ctx, lp.region, id),
+        [lp.exit_a, lp.normal_exit, lp.exit_b]
+    );
 }
```

---

### Incident Patch 3: `b1b8e695` (2026-12-18)
**Commit Message**: fix(mir-transforms): budget constant aggregate forwarding per function (#1972)

## What This PR Does

Scopes aggregate-projection forwarding per `MirFuncOp` and runs each
function to its own fixed point so earlier kernels cannot starve later
kernels out of register promotion:

1. **Per-Function Fixed-Point Aggregate Forwarding (`mir-transforms`)**
2. **Block-Ordered Array Store Erasure & Multi-Kernel / Post-Unroll
Tests (`mir-transforms`)**

---

### 1. Why Kernels Past #64 Were Left in Stack Memory

`forward_constant_projected_aggregates` promotes single-store local
arrays and tile wrappers (`let tile = [a, b, c, d]; let out = tile[3];`
-> `let out = d;`) into registers when scalar `mem2reg` skips
element-address projections. Previously, it rewrote one candidate per
round inside a single `0..64` loop shared across the **entire module**,
starving later functions once 64 candidates had been rewritten.

```text
BEFORE (65+ kernels or >64 unrolled tiles in one kernel):
  ModuleOp -> 1 shared 64-round cap (1 candidate/round)
              kernel_0 .. kernel_63: promoted to registers (0 loads)
              kernel_64+:            starved (left in stack memory)

AFTER:
  ModuleOp -> per-

**File**: `cuda-oxide/crates/mir-transforms/src/forward_compiler_result_bundles.rs` (modified, +326/-35)
```diff
@@ -13,21 +13,22 @@
 //! the original SSA results.  For wide operations this can become a large
 //! insertvalue/store/GEP/load web and materially change register allocation.
 //!
-//! This pass is deliberately narrower than aggregate SROA.  It considers only
-//! importer-marked `mir.compiler_result_bundle` constructors and rewrites only
-//! after proving the complete boundary:
+//! This module provides two fail-closed aggregate-forwarding entry points, both
+//! deliberately narrower than general aggregate SROA:
 //!
-//! * the construct tree contains every result of exactly one producer, in order;
-//! * the outer bundle has one non-volatile store to one local alloca;
-//! * the alloca has no other stores, copies, escapes, or unknown pointer users;
-//! * every read is a non-volatile load through constant projections, or through
-//!   one terminal array projection whose unsigned runtime index is proven to be
-//!   `value % C` or guarded by an exact `assert(index < C)` with a small constant
-//!   candidate set;
-//! * the producer/store dominate every rewritten load.
+//! 1. [`forward_compiler_result_bundles`] (`require_marker = true`): considers
+//!    only importer-marked `mir.compiler_result_bundle` constructors whose
+//!    construct tree captures every result of one producer in order, with reads
+//!    through constant projections or a proven bounded terminal array index.
+//! 2. [`forward_constant_projected_aggregates`] (`require_marker = false`):
+//!    collapses same-block element-populated local arrays, forwards single-store
+//!    aggregate copy chains, and forwards unmarked `MirConstruct*` aggregates
+//!    (such as `TmemFragment` and `RegisterTile`) whose reads are all constant
+//!    field/element projections dominated by the single store.
 //!
-//! Any failed proof leaves the IR untouched.  Ordinary Rust aggregates are
-//! never candidates because only the importer can attach the marker.
+//! Both entry points require a single non-volatile store to a local alloca with
+//! no other writes, escapes, or unknown pointer users, and prove dominance for
+//! every rewritten load. Any failed proof leaves the IR untouched.
 
 use dialect_mir::{
     attributes::{COMPILER_RESULT_BUNDLE_ATTR_KEY, CompilerResultBundleAttr},
@@ -40,7 +41,10 @@ use dialect_mir::{
 };
 use pliron::{
     basic_block::BasicBlock,
-    builtin::types::{IntegerType, Signedness},
+    builtin::{
+        ops::ModuleOp,
+        types::{IntegerType, Signedness},
+    },
     context::{Context, Ptr},
     graph::{ControlFlowGraph, dominance::DomInfo},
     irbuild::{
@@ -57,27 +61,36 @@ use pliron::{
 };
 use rustc_hash::FxHashSet;
 
+/// Proven bounded runtime array index for a terminal bundle projection.
 #[derive(Clone, Copy)]
 enum BoundedIndex {
+    /// Remainder-bounded index (`value % C`) already guaranteed in range.
     Direct(Value),
+    /// Guarded index proven `< bound` by a dominating `mir.assert`.
     Asserted { index: Value, bound: Value },
 }
 
+/// SSA replacement chosen for one dominated aggregate load.
 #[derive(Clone, Copy)]
 enum LoadReplacement {
+    /// Direct leaf scalar or sub-aggregate operand from the construct tree.
     Direct(Value),
+    /// Bounded runtime extraction from an array constructor value.
     BoundedArrayElement {
         array: Value,
         index: BoundedIndex,
         result_type: TypeHandle,
     },
 }
 
+/// Pairing of an original `MirLoadOp` with its proven SSA replacement.
 #[derive(Clone, Copy)]
 struct LoadForwarding {
     load: Ptr<Operation>,
     replacement: LoadReplacement,
 }
+
+/// Complete validated rewrite plan for one single-store local aggregate slot.
 struct ForwardingPlan {
     store: Ptr<Operation>,
     bundle_nodes: Vec<Ptr<Operation>>,
@@ -109,27 +122,64 @@ pub fn forward_constant_projected_aggregates(
     forward_bundles_inner(module, ctx, analyses, verbose, false)
 }
 
+/// Partition `module` into per-function scopes (falling back to `module` itself
+/// for standalone function or region roots) and forward each scope to a fixed point.
 fn forward_bundles_inner(
     module: Ptr<Operation>,
     ctx: &mut Context,
     analyses: &mut AnalysisManager,
     verbose: bool,
     require_marker: bool,
+) -> Result<usize> {
+    let mut scopes = if Operation::get_op::<ModuleOp>(module, ctx).is_some() {
+        crate::unroll::collect_functions(module, ctx)
+    } else {
+        Vec::new()
+    };
+    if scopes.is_empty() {
+        scopes.push(module);
+    }
+
+    let mut forwarded_loads = 0;
+    for scope in scopes {
+        forwarded_loads += forward_in_scope(scope, module, ctx, analyses, require_marker)?;
+    }
+
+    if forwarded_loads > 0 && verbose {
+        eprintln!(
+            "compiler-result forwarding: replaced {forwarded_loads} aggregate projection load(s)"
+        );
+    }
+    Ok(forwarded_loads)
+}
+
+/// Forward eligible aggregates inside `scope` until no further rewrite applies.
+///
+/// Every non-empty round s
```

#### Recent Merged Pull Requests:
- **PR #1975** (2026-12-17): ci: move CUDA 13.5.0 lanes to 13.5.1 (@roivanov)
- **PR #1974** (2026-12-18): fix(mir-transforms): order loops by region and scale prep rounds (@seddonm1)
- **PR #1972** (2026-12-18): fix(mir-transforms): budget constant aggregate forwarding per function (@seddonm1)
- **PR #1970** (2026-12-18): fix(collector): add device roots in an order independent of -C metadata (@seddonm1)
- **PR #1966** (2026-12-10): fix(cuda-oxide): prevent K=64 mailbox wraparound in Blackwell GEMM SoL and refresh READMEs (@nihalpasham)
- **PR #1964** (2026-12-09): fix(cuda-oxide): resolve Windows nvcc.exe for tilelib_relu and gate smoketest skips (@nihalpasham)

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

## X. collector): add device roots in an order independent of -C metadata

**RULE**:
When implementing operations in `cuda-oxide/crates/rustc-codegen-cuda/src/collector.rs`, engineers MUST enforce rigorous boundary validation, safe state transitions, and memory/concurrency invariants as established by production defect remediation in NVIDIA/cuda-rust. All inputs crossing module boundaries must be explicitly verified before state persistence.

**WHY**:
Prevents defects observed in production commit `9276b04a`: collector): add device roots in an order independent of -C metadata. Unvalidated execution paths cause runtime exceptions, race conditions, and silent state corruption under concurrent workloads.

**WHEN TO APPLY**:
Subsystems managing Rust data structures, boundary deserialization, API parsing, or resource lifecycles matching `cuda-oxide/crates/rustc-codegen-cuda/src/collector.rs`.

**VERIFIED IMPLEMENTATION PATTERN**:
```rust
// Verified production-grade fix pattern:
    GenericArgKind, GenericArgsRef, Instance, InstanceKind, ShimKind, Ty, TyCtxt, TyKind,
    TypeVisitableExt, TypingEnv,
    let mut kernel_roots = Vec::new();
                let fqdn = collector.fqdn(*instance);
                let structural_key = structural_instance_key(tcx, *instance);
                kernel_roots.push(PendingKernelRoot {
                    base_name,
                    fqdn,
                    structural_key,
                    export_name,
                    symbol: tcx.symbol_name(*instance).name,
                    instance: *instance,
                });
    // CGU iteration order can change with -C metadata. Seed the worklist in
    // name order so those changes don't reorder the device module. Sort by
    // base name, then by the path with its generic arguments: a generic
    // kernel's export name ends in a type hash, which itself changes with
    // -C metadata. When display paths tie (for example, local closures in a
    // generic helper only print their span), break ties with a structural
    // key that walks parent substitutions without crate metadata hashes.
    kernel_roots.sort_unstable_by(|a, b| {
        (&a.base_name, &a.fqdn, &a
```

**NEGATIVE CONSTRAINT**:
```rust
// Induced defect failure mode:
    GenericArgsRef, Instance, InstanceKind, ShimKind, Ty, TyCtxt, TyKind, TypeVisitableExt,
    TypingEnv,
                collector.add_root(*instance, true, export_name);
                found = true;
    {
        for cgu in cgus {
            for (item, _data) in cgu.items() {
                if let MonoItem::Fn(instance) = item
                    // Host-only metadata, never device code (see the kernel scan).
                    && !is_tile_export_meta_symbol(&tcx.def_path_str(instance.def_id()))
                    && is_device_function(tcx, instance.def_id())
                    && is_fully_monomorphized(tcx, *instance)
                    && !collector.is_seen(*instance)
                {
                    let raw_name = tcx.def_path_str(instance.def_id());
                    // Skip closures inside device functions
                    if raw_name.contains("{closure") || raw_name.contains("::closure") {
                        continue;
                    }
                    if has_kernels && !is_exported_device_symbol(&raw_name) {
                        continue;
                    }
```

**VERIFICATION METHOD**:
Automated regression test asserting that input states reproducing defect `9276b04a` are properly handled with clean fallback behavior.


## 3. Application to AI-Builder-Brain Project Construction
- **Applied Blueprints**: `astro-tailwind-v4`, `fullstack-ai-saas`, `universal-native-factory`
- **Regression Shield**: Prevents architectural drift across construction cycles.

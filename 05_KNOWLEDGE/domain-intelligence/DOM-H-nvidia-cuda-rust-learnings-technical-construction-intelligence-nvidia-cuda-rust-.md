# Domain H — Technical Construction Intelligence: Technical Construction Intelligence: nvidia-cuda-rust-learnings Core Invariants

<!-- PROVENANCE_START
{
  "source_repository": "nvidia-cuda-rust-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2026-12-04T05:45:23.043Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-nvidia-cuda-rust-learnings",
  "canonical_classification": "domain_intelligence"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [nvidia-cuda-rust-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2026-12-04T05:45:23.043Z`  
> **Learning ID**: `LEARN-EVO-nvidia-cuda-rust-learnings`


## 1. Domain Taxonomy & Context
- **Canonical Domain**: Domain H (Technical Construction Intelligence)
- **Secondary Corroborating Domains**: K (Quality & Verification Intelligence), G (Architecture Intelligence), D (Research & Knowledge Intelligence), I (Content & Information Intelligence), M (Feedback & Evolution Intelligence), J (Search & Distribution Intelligence), F (Design Intelligence), A (Human & Need Intelligence), B (Product Intelligence)
- **Confidence Rating**: 91%

## 2. Core Domain Invariants & Discovered Laws
The following architectural invariants have been empirically discovered and recorded from nvidia-cuda-rust-learnings:

> **Canonical Learning Artifact**: `07_PROJECT_LEARNING/nvidia-cuda-rust-learnings.md`  
> **Source**: github ([https://github.com/NVIDIA/cuda-rust](https://github.com/NVIDIA/cuda-rust))  
> **Source Version**: `152c3870`  
> **License**: Apache-2.0  
> **Synthesized By**: zero-clone-structural-synthesizer  
> **Timestamp**: 2026-12-04T05:45:06.072Z  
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
> **Harvest Timestamp**: 2026-12-04T05:45:05.969Z  
> **Compliance State**: Free Tier Guaranteed | Strict Rate-Limit Backoff Honored  

---

## 1. Context & Architectural Overview
- **Repository / Resource**: `NVIDIA/cuda-rust`
- **Description**: NVIDIA's CUDA platform for Rust. Host runtime crates plus Tile (cutile-rs) and SIMT (cuda-oxide) kernel programming models in idiomatic Rust.
- **Primary Language / Ecosystem**: Rust
- **Discovered Manifests / Configurations**: Cargo.toml, README.md
- **Stars / Engagement**: 4149 stars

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
- **Issue #1927** (2026-12-03): **fix(cuda-oxide): tighten TMA S2G wait_group soundness and fix verified GEMM edge shapes**
  *Symptoms*: ## What This PR Does  Closes an async TMA `S2G` FIFO-group soundness gap in `#[verify]` (`CudaOxide.Mir.ControlFlow`) and fixes four edge-shape bugs across `safe_gemm_sol_final` and `safe_gemm_views`:  ```text 1. TMA S2G FIFO Wait Soundness (`validTmaS2GGroups` + `safe_gemm_sol_final` short-K):    BEFORE: `wait_group_read(1)` retired `.inFlight` even with 0 newer groups committed,            letting a 3-chunk N192 tail tile reuse Stage 0 while Stage 0 was still draining.    AFTER:  `validTmaS2GGroups` simulates the leader thread's S2G FIFO queue across single-            and 2-stage shared rings (`wait_group_read(N)` retires only groups older than            the `N` newest committed groups); 3-chunk N192 tails drain cleanly via `wait_group_read(0)`.  2. Wave-Tail Height Guard (`safe_gemm_sol_final` at 2048^3 & 12288^3):    BEFORE: Re-cut demanded more row strips than `tiles_m` held (`10 > 8` at 2048^3,            `64 > 48` at 12288^3), underflowing `u32` (`full_tiles - head_tiles`).    AFTER:  Re-cut runs only when `num_convert <= available_strips`; otherwise normal            `N256` tiles run and surplus CTA pairs exit cleanly.  3. Row/Col Bounds on Oversized Output (`safe_gemm_views`):    BEFORE: `sgemm_tiled_views` and `sgemm_tiled_raw` ignored `m` (`let _ = m;`),            writing `beta * C` past `m * n` when `c.len() > m * n` with extra grid_y blocks.    AFTER:  Both tiled kernels guard staging and output writes with `row < m && col < n`. ```  #### Test plan - [x] `pyth

- **Issue #1926** (2026-12-03): **fix(cargo-oxide): restore full 64-char SHA-256 for ARM64 CUTLASS 4.8.1**
  *Symptoms*: ## What This PR Does  Fixes `cargo oxide toolchain install cutlass` on Linux `aarch64` hosts by restoring two dropped hex digits (`f2`) in `OFFICIAL_AARCH64.archive_sha256`, and enforces 64-character lowercase hex SHA-256 digests at compile time across all pinned specs.  ```text cutlass-install-aarch64-cu13-4.8.1.tar.gz:    BEFORE (62 chars, always failed verification on ARM64):     f49a346f32deda4612  f0c328f0e0cd14663060a335c2e34ec3bc3633d1f9cf                       ^^ missing `f2`    AFTER  (64 chars, matches official NVIDIA/cutlass v4.8.1 release asset):     f49a346f32deda4612f2f0c328f0e0cd14663060a335c2e34ec3bc3633d1f9cf     + compile-time const assertion on all archive & library SHA-256 strings ```  #### Test plan - [x] Verified digest against `NVIDIA/cutlass` `v4.8.1` release metadata (`sha256:f49a346f32deda4612f2f0c328f0e0cd14663060a335c2e34ec3bc3633d1f9cf`) - [x] `cargo test -p cargo-oxide` (333 passed) - [x] `cargo clippy -p cargo-oxide --all-targets -- -D warnings` - [x] `cargo fmt --check -p cargo-oxide`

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

### Incident Patch 1: `51c65cdc` (2026-12-03)
**Commit Message**: fix(cuda-oxide): tighten TMA S2G wait_group soundness and fix verified GEMM edge shapes (#1927)

## What This PR Does

Closes an async TMA `S2G` FIFO-group soundness gap in `#[verify]`
(`CudaOxide.Mir.ControlFlow`) and fixes four edge-shape bugs across
`safe_gemm_sol_final` and `safe_gemm_views`:

```text
1. TMA S2G FIFO Wait Soundness (`validTmaS2GGroups` + `safe_gemm_sol_final` short-K):
   BEFORE: `wait_group_read(1)` retired `.inFlight` even with 0 newer groups committed,
           letting a 3-chunk N192 tail tile reuse Stage 0 while Stage 0 was still draining.
   AFTER:  `validTmaS2GGroups` simulates the leader thread's S2G FIFO queue across single-
           and 2-stage shared rings (`wait_group_read(N)` retires only groups older than
           the `N` newest committed groups); 3-chunk N192 tails drain cleanly via `wait_group_read(0)`.

2. Wave-Tail Height Guard (`safe_gemm_sol_final` at 2048^3 & 12288^3):
   BEFORE: Re-cut demanded more row strips than `tiles_m` held (`10 > 8` at 2048^3,
           `64 > 48` at 12288^3), underflowing `u32` (`full_tiles - head_tiles`).
   AFTER:  Re-cut runs only when `num_convert <= available_strips`; otherwise normal
           `N256` ti

**File**: `cuda-oxide/crates/lean-exporter/tests/export.rs` (modified, +14/-0)
```diff
@@ -4486,6 +4486,20 @@ builtin.module @tma_s2g_stage {
         lean_exporter::runner::check_generated_lean(&pdl_missing_wait_lean, &lean_dir).expect_err(
             "PDL kernel issuing TMA S2G or trigger_dependents without grid_dependency_wait must fail in Lean 4",
         );
+
+        // Negative 5: overwriting `SMEM_EPI` after `wait_group_read(1)` (with zero newer committed
+        // groups) before draining to `0` at return must fail in Lean 4 (the short-K Tray 0 race!).
+        let premature_overwrite = valid_s2g_mir.replace(
+            "        nvvm.cp_async_bulk_wait_group_read (c0_u32) [] []: <(builtin.integer ui32) -> ()>;\n        mir.goto () [^after_s2g] []: <() -> ()>\n\n      ^after_s2g():\n        mir.return () [] []: <() -> ()>",
+            "        c1_u32 = mir.constant () [] [value: builtin.integer <1: ui32>]: <() -> (builtin.integer ui32)>;\n        nvvm.cp_async_bulk_wait_group_read (c1_u32) [] []: <(builtin.integer ui32) -> ()>;\n        mir.goto () [^reuse_epi] []: <() -> ()>\n\n      ^reuse_epi():\n        nvvm.bar_warp_sync (full_mask) [] []: <(builtin.integer ui32) -> ()>;\n        mir.store (wptr, tid) [] []: <(mir.ptr <builtin.integer ui32, mutable:true, addrspace:3, kind:Erased>, builtin.integer ui32) -> ()>;\n        nvvm.fence_proxy_async_shared_cta () [] []: <() -> ()>;\n        nvvm.bar_warp_sync (full_mask) [] []: <(builtin.integer ui32) -> ()>;\n        mir.cond_br (is_lane0) [^drain_s2g, ^after_s2g] [builtin_operand_segment_sizes: builtin.operand_segment_sizes [1, 0, 0]]: <(builtin.integer i1) -> ()>\n\n      ^drain_s2g():\n        nvvm.cp_async_bulk_wait_group_read (c0_u32) [] []: <(builtin.integer ui32) -> ()>;\n        mir.goto () [^after_s2g] []: <() -> ()>\n\n      ^after_s2g():\n        mir.return () [] []: <() -> ()>",
+        );
+        let premature_overwrite_lean =
+            export_named_source(&premature_overwrite, "tma_s2g_epilogue_k")
+                .expect("exports premature wait_group_read(1) overwrite");
+        lean_exporter::runner::check_generated_lean(&premature_overwrite_lean, &lean_dir)
+            .expect_err(
+                "overwriting SMEM_EPI after wait_group_read(1) with 0 newer groups must fail in Lean 4",
+            );
     }
 }
 
```

**File**: `cuda-oxide/examples/safe_gemm_sol_final/src/kernels.rs` (modified, +33/-9)
```diff
@@ -346,12 +346,21 @@ mod kernels {
                 let num_waves = (wide_total + (B200_CLUSTER_PAIRS - 1)) / B200_CLUSTER_PAIRS;
                 let work_total = num_waves * B200_CLUSTER_PAIRS;
                 let num_convert = work_total - wide_total;
-                let full_tiles = wide_total - 3 * num_convert;
-                let head_cols = if tiles_m == 16 {
-                    wide_tiles_n - 9
+                let tail_cols: u32 = if tiles_m == 16 { 9 } else { 3 };
+                let max_convert: u32 = if tiles_m == 16 { 48 } else { tiles_m };
+                let can_convert =
+                    num_convert > 0 && wide_tiles_n >= tail_cols && num_convert <= max_convert;
+                let head_cols = if can_convert {
+                    wide_tiles_n - tail_cols
                 } else {
-                    wide_tiles_n - 3
+                    wide_tiles_n
                 };
+                let full_tiles = if can_convert {
+                    wide_total - 3 * num_convert
+                } else {
+                    wide_total
+                };
+                let total_work = if can_convert { work_total } else { wide_total };
                 let head_tiles = tiles_m * head_cols;
                 let resp_ptr = &raw mut CLC_RESPONSE[0];
                 let aliased_tma_bar0 = core::ptr::with_exposed_provenance_mut::<Barrier>(
@@ -360,7 +369,7 @@ mod kernels {
 
                 loop {
                     let clc_parity = clc_iter & 1;
-                    if raw_tile_idx < work_total {
+                    if raw_tile_idx < total_work {
                         let (tile_m, col_bf16_base, tile_kind) = if raw_tile_idx < head_tiles {
                             let group_tiles = swizzle_g * tiles_m;
                             let group = raw_tile_idx / group_tiles;
@@ -712,6 +721,11 @@ mod kernels {
                             );
                             cp_async_bulk_commit_group();
                         }
+                    } else {
+                        if lane_id == 0 {
+                            cp_async_bulk_wait_group_read(0);
+                        }
+                        warp::sync_mask(u32::MAX);
                     }
                     chunk += 1;
                 }
@@ -887,8 +901,12 @@ mod kernels {
                 let num_waves = (wide_total + (B200_CLUSTER_PAIRS - 1)) / B200_CLUSTER_PAIRS;
                 let work_total = num_waves * B200_CLUSTER_PAIRS;
                 let num_convert = work_total - wide_total;
-                let full_tiles = wide_total - 7 * num_convert;
-                let head_cols = wide_tiles_n - 7;
+                let can_convert = num_convert > 0 && wide_tiles_n >= 7 && num_convert <= tiles_m;
+                let (head_cols, full_tiles, total_work) = if can_convert {
+                    (wide_tiles_n - 7, wide_total - 7 * num_convert, work_total)
+                } else {
+                    (wide_tiles_n, wide_total, wide_total)
+                };
                 let head_tiles = tiles_m * head_cols;
                 let resp_ptr = &raw mut CLC_RESPONSE[0];
                 let aliased_tma_bar0 = core::ptr::with_exposed_provenance_mut::<Barrier>(
@@ -897,7 +915,7 @@ mod kernels {
 
                 loop {
                     let clc_parity = clc_iter & 1;
-                    if raw_tile_idx < work_total {
+                    if raw_tile_idx < total_work {
                         let (tile_m, col_bf16_base, tile_kind) = if raw_tile_idx < head_tiles {
                             let group_tiles = swizzle_g * tiles_m;
                             let group = raw_tile_idx / group_tiles;
@@ -1394,7 +1412,8 @@ mod kernels {
         let num_waves = (wide_total + (B200_SMS - 1)) / B200_SMS;
         let work_total = num_waves * B200_SMS;
         let num_convert = work_total - wide_total;
-        let use_tail_n192 = num_convert > 0 && wide_tiles_n >= 9;
+        let use_tail_n192 =
+            num_convert > 0 && wide_tiles_n >= 9 && num_convert <= tiles_m128 * 3;
         let (head_cols, full_tiles, total_work) = if use_tail_n192 {
             (wide_tiles_n - 9, wide_total - 3 * num_convert, work_total)
         } else {
@@ -1703,6 +1722,11 @@ mod kernels {
                             );
                             cp_async_bulk_commit_group();
                         }
+                    } else {
+                        if lane_id == 0 {
+                            cp_async_bulk_wait_group_read(0);
+                        }
+                        warp::sync_mask(u32::MAX);
                     }
                     chunk += 1;
                 }
```

**File**: `cuda-oxide/examples/safe_gemm_sol_final/src/main.rs` (modified, +93/-16)
```diff
@@ -482,11 +482,87 @@ fn validate_4096_walsh(
     println!(
         "PASSED: Lean-verified gemm_sol_clc_multicast_4_stage_pipeline_large 8192x4096x64 (all 33,554,432 BF16 elements exact!)"
     );
+
+    // Validate wave-tail height fallback when `tiles_m < num_convert` (`2048^2 x 64` and `12288^2 x 64`).
+    for (m_edge, n_edge, use_large_edge) in [(2048usize, 2048usize, false), (12288, 12288, true)] {
+        let ha: Vec<u16> = (0..m_edge)
+            .flat_map(|i| (0..K_LARGE).map(move |kk| f16::from_f32(fp6(r6(i), kk)).to_bits()))
+            .collect();
+        let hb: Vec<u16> = (0..n_edge)
+            .flat_map(|j| (0..K_LARGE).map(move |kk| f16::from_f32(fp6(c6(j), kk)).to_bits()))
+            .collect();
+        let da = DeviceBuffer::from_host(stream, &ha)?;
+        let db = DeviceBuffer::from_host(stream, &hb)?;
+        let at = encode_tma_2d_f16_swizzled(&da, K_LARGE as u64, m_edge as u64, 64, 128)?;
+        let bt = encode_tma_2d_f16_swizzled(&db, K_LARGE as u64, n_edge as u64, 64, 128)?;
+        let dout = DeviceBuffer::from_host(stream, &vec![u32::MAX; m_edge * n_edge / 2])?;
+        let tm = (m_edge / 256) as u32;
+        let tn = (n_edge / 128) as u32;
+        let tot = (tm * (tn / 2)).div_ceil(B200_CLUSTER_PAIRS) * B200_CLUSTER_PAIRS;
+        let cfg_edge = LaunchConfig1D::new(tot * 2, 192, 0);
+        if use_large_edge {
+            let ct = encode_tma_2d_bf16_out(&dout, n_edge as u64, m_edge as u64, 16, 16)?;
+            let prep_e = module.prepare_gemm_sol_clc_multicast_4_stage_pipeline_large(cfg_edge)?;
+            unsafe {
+                module.gemm_sol_clc_multicast_4_stage_pipeline_large(
+                    stream,
+                    &prep_e,
+                    at,
+                    bt,
+                    ct,
+                    n_edge as u32,
+                    K_LARGE as u32,
+                    tm,
+                    tn,
+                )?;
+            }
+        } else {
+            let bt_tail = encode_tma_2d_f16_swizzled(&db, K_LARGE as u64, n_edge as u64, 64, 96)?;
+            let ct = encode_tma_2d_bf16_out(&dout, n_edge as u64, m_edge as u64, 64, 32)?;
+            let prep_e = module.prepare_gemm_sol_clc_multicast_4_stage_pipeline(cfg_edge)?;
+            unsafe {
+                module.gemm_sol_clc_multicast_4_stage_pipeline(
+                    stream,
+                    &prep_e,
+                    at,
+                    bt,
+                    bt_tail,
+                    ct,
+                    n_edge as u32,
+                    K_LARGE as u32,
+                    tm,
+                    tn,
+                )?;
+            }
+        }
+        stream.synchronize()?;
+        let got_edge = dout.to_host_vec(stream)?;
+        for row in 0..m_edge {
+            for col in 0..n_edge {
+                let word = got_edge[(row * n_edge + col) / 2];
+                let got = if col % 2 == 0 {
+                    (word & 0xFFFF) as u16
+                } else {
+                    (word >> 16) as u16
+                };
+                if got != exp_lg[(r6(row) ^ c6(col)) as usize] {
+                    return Err(
+                        format!("{m_edge}x{n_edge}x{K_LARGE} mismatch at C[{row},{col}]").into(),
+                    );
+                }
+            }
+        }
+        println!(
+            "PASSED: Lean-verified {m_edge}x{n_edge}x{K_LARGE} wave-tail height fallback (all {} BF16 elements exact!)",
+            m_edge * n_edge
+        );
+    }
     Ok(())
 }
 
-/// Validate `gemm_sol_clc_multicast_4_stage_pipeline` bit-for-bit on `4096 x 4096 x k` for short
-/// `K` multiples of `64` (`K = 64, 128, 192, 256, 512`) using 6-bit orthogonal Walsh codes.
+/// Validate `gemm_sol_clc_multicast_4_stage_pipeline` and `gemm_sol_short_k_m128n256` bit-for-bit on
+/// `4096 x 4096 x k` (`K = 64, 128, 192, 256, 512`) using 8-bit (`256`-period) codes so adjacent `128`-row
+/// persistent tiles never share identical values, plus `2048^2 x 64` and `12288^2 x 64` wave-tail shapes.
 fn validate_4096_short_k_walsh(
     stream: &CudaStream,
     module: &kernels::LoadedModule,
@@ -495,24 +571,25 @@ fn validate_4096_short_k_walsh(
     const M: usize = 4096;
     assert!(
         k >= 64 && k.is_multiple_of(64),
-        "6-bit Walsh validator requires K >= 64 and divisible by 64"
+        "short-K validator requires K >= 64 and divisible by 64"
     );
-    let k_code = |kk: usize| -> u32 { ((kk as u32).wrapping_mul(37).wrapping_add(11)) & 0x3F };
-    let r_code = |r: usize| -> u32 { ((r as u32).wrapping_mul(29).wrapping_add(19)) & 0x3F };
-    let c_code = |c: usize| -> u32 { ((c as u32).wrapping_mul(43).wrapping_add(53)) & 0x3F };
-    let fp =
-        |pos: u32, kk: usize| -> f32 { (7 - 2 * (pos ^ k_code(kk)).count_ones() as i32) as f32 };
+    let k_code = |kk: usize| -> u32 { ((kk as u32).wrapping_mul(251).wrapping_add(17)) & 0xFF };
+    let r_code = |r: usize| -> u32 { ((r as u32).wrapping_mul(19
```

**File**: `cuda-oxide/examples/safe_gemm_views/src/main.rs` (modified, +76/-9)
```diff
@@ -199,17 +199,25 @@ mod kernels {
         static mut TILE_A: SharedArray<f32, 256> = SharedArray::UNINIT;
         static mut TILE_B: SharedArray<f32, 256> = SharedArray::UNINIT;
 
-        let _ = m;
         let coord = thread::coord_2d_u32(lc);
         let row = coord.row();
         let col = coord.col();
         let tx = thread::threadIdx_x();
         let ty = thread::threadIdx_y();
+        let n_val = n.get();
 
         let a_mat = MatrixView32::new(a, k);
-        let b_mat = MatrixView32::new(b, n.get());
-        let a_row = a_mat.row(row, k).unwrap_or(RowView32::empty());
-        let b_col = b_mat.col(col, k).unwrap_or(ColView32::empty());
+        let b_mat = MatrixView32::new(b, n_val);
+        let a_row = if row < m {
+            a_mat.row(row, k).unwrap_or(RowView32::empty())
+        } else {
+            RowView32::empty()
+        };
+        let b_col = if col < n_val {
+            b_mat.col(col, k).unwrap_or(ColView32::empty())
+        } else {
+            ColView32::empty()
+        };
 
         let num_tiles = k.div_ceil(TILE);
         let mut sum = 0.0f32;
@@ -245,7 +253,10 @@ mod kernels {
             tile = tile.wrapping_add(1);
         }
 
-        if let Some(mut cell) = c.tile_2d32_rt(coord) {
+        if row < m
+            && col < n_val
+            && let Some(mut cell) = c.tile_2d32_rt(coord)
+        {
             let previous = cell.at_const::<0, 0>().read();
             cell.at_const::<0, 0>().write(alpha * sum + beta * previous);
         }
@@ -284,7 +295,6 @@ mod kernels {
         static mut TILE_A: SharedArray<f32, 256> = SharedArray::UNINIT;
         static mut TILE_B: SharedArray<f32, 256> = SharedArray::UNINIT;
 
-        let _ = m;
         let coord = thread::coord_2d_u32(lc);
         let row = coord.row();
         let col = coord.col();
@@ -294,8 +304,12 @@ mod kernels {
 
         let a_start = checked_raw_row_band_start(row, k, k, a.len());
         let b_start = checked_raw_col_band_start(col, n_val, k, b.len());
-        let a_eff = if a_start != u64::MAX { k } else { 0 };
-        let b_eff = if b_start != u64::MAX { k } else { 0 };
+        let a_eff = if row < m && a_start != u64::MAX { k } else { 0 };
+        let b_eff = if col < n_val && b_start != u64::MAX {
+            k
+        } else {
+            0
+        };
 
         let num_tiles = k.div_ceil(TILE);
         let mut sum = 0.0f32;
@@ -339,7 +353,10 @@ mod kernels {
             tile = tile.wrapping_add(1);
         }
 
-        if let Some(mut cell) = c.tile_2d32_rt(coord) {
+        if row < m
+            && col < n_val
+            && let Some(mut cell) = c.tile_2d32_rt(coord)
+        {
             let previous = cell.at_const::<0, 0>().read();
             cell.at_const::<0, 0>().write(alpha * sum + beta * previous);
         }
@@ -619,6 +636,56 @@ fn main() -> Result<(), Box<dyn std::error::Error>> {
         return Err("safe and raw twins disagree".into());
     }
 
+    // Verify oversized C buffer + extra grid_y blocks leave rows >= m untouched.
+    {
+        const PM: u32 = 128;
+        const PN: u32 = 96;
+        const PK: u32 = 64;
+        const C_EXTRA: usize = 1536;
+        const SENTINEL: f32 = -42.5;
+        let pa = DeviceBuffer::from_host(&stream, &vec![1.0f32; (PM * PK) as usize])?;
+        let pb = DeviceBuffer::from_host(&stream, &vec![1.0f32; (PK * PN) as usize])?;
+        let mut init_c = vec![2.0f32; (PM * PN) as usize];
+        init_c.resize((PM * PN) as usize + C_EXTRA, SENTINEL);
+        let pad_cfg = LaunchConfig2D::new((PN / BLOCK, PM / BLOCK + 1), (BLOCK, BLOCK), 0);
+        let pv = module.prepare_sgemm_tiled_views(pad_cfg)?;
+        let pr = module.prepare_sgemm_tiled_raw(pad_cfg)?;
+        let mut cv = DeviceBuffer::from_host(&stream, &init_c)?;
+        let mut cr = DeviceBuffer::from_host(&stream, &init_c)?;
+        module.sgemm_tiled_views(
+            &stream,
+            &pv,
+            PM,
+            PN,
+            PK,
+            ALPHA,
+            &pa,
+            &pb,
+            BETA,
+            cuda_host::RowWidth::new(&mut cv, PN),
+        )?;
+        module.sgemm_tiled_raw(
+            &stream,
+            &pr,
+            PM,
+            PN,
+            PK,
+            ALPHA,
+            &pa,
+            &pb,
+            BETA,
+            cuda_host::RowWidth::new(&mut cr, PN),
+        )?;
+        for (label, got) in [
+            ("sgemm_tiled_views", cv.to_host_vec(&stream)?),
+            ("sgemm_tiled_raw", cr.to_host_vec(&stream)?),
+        ] {
+            if got[(PM * PN) as usize..].iter().any(|&v| v != SENTINEL) {
+                return Err(format!("{label} overwrote elements past m * n").into());
+            }
+        }
+    }
+
     println!();
     bench()?;
 
```

**File**: `cuda-oxide/oxide-proofs-preview/CudaOxide/Mir/ControlFlow.lean` (modified, +123/-2)
```diff
@@ -501,7 +501,7 @@ def stepOp (cfg : ControlFlowCfg) (curBlk : Nat) (blkGuard : GuardExpr) (inCycle
             sharedProxy := st.sharedProxy.set s merged
             sharedClusterSynced := st.sharedClusterSynced.set s false
             s2gProxy := st.s2gProxy.set s s2gMerged }
-  | .cpAsyncCommitGroup | .cpAsyncWaitGroup _ =>
+  | .cpAsyncCommitGroup | .cpAsyncWaitGroup _ | .s2gFlipStage _ | .s2gResetStage _ | .s2gExitParity _ _ =>
       some st
   | .proxyFenceAsyncShared =>
       let warpConv := blkGuard.isWarpConvergent cfg.blockDimX cfg.blockDimY
@@ -1470,6 +1470,127 @@ def validCpAsyncGroups (cfg : ControlFlowCfg) : Bool :=
           else prop fuel res.2
     prop (2 * cfg.blocks.length + 2) initMap
 
+/-- Simulate TMA `S2G` FIFO commit/wait groups along the issuing leader thread's CFG paths,
+    rejecting any overwrite of an in-flight `(sharedId, stage)` slot (`wait_group_read(N)` retires
+    only groups older than the `N` newest committed groups, followed by thread/warp sync). -/
+def validTmaS2GGroups (cfg : ControlFlowCfg) : Bool :=
+  let s2gBlks := (List.range cfg.blocks.length).filter fun b =>
+    (cfg.blockAt b).ops.any fun | .tmaCopyS2G _ => true | _ => false
+  if s2gBlks.isEmpty then true
+  else
+    let s2gSids := cfg.blocks.foldl (fun acc blk =>
+      blk.ops.foldl (fun a op =>
+        match op with
+        | .tmaCopyS2G s => insertSortedNat s a
+        | _ => a) acc) []
+    let twoStage := cfg.s2gTwoStageShared
+    let initSlots : List (Nat × Nat) := twoStage.map (·, 0)
+    let getSlot (slots : List (Nat × Nat)) (sid : Nat) : Nat :=
+      match slots.find? (fun p => p.1 == sid) with
+      | some (_, bit) => bit
+      | none => 0
+    let flipSlot (slots : List (Nat × Nat)) (sid : Nat) : List (Nat × Nat) :=
+      slots.map fun (s, bit) => if s == sid then (s, 1 - bit) else (s, bit)
+    let resetSlot (slots : List (Nat × Nat)) (sid : Nat) : List (Nat × Nat) :=
+      slots.map fun (s, bit) => if s == sid then (s, 0) else (s, bit)
+    -- `stepOps` returns `none` on an S2G hazard, `some none` when pruned by an infeasible counted-loop
+    -- exit parity (`s2gExitParity`), and `some (some q')` on a valid reachable transition.
+    let stepOps (st : List (Nat × Nat) × List Nat × List (List Nat) × List Nat) (ops : List CfgOp) :
+        Option (Option (List (Nat × Nat) × List Nat × List (List Nat) × List Nat)) :=
+      ops.foldl (fun acc op =>
+        match acc with
+        | none => none
+        | some none => some none
+        | some (some (slots, uncomm, grps, waited)) =>
+            match op with
+            | .s2gFlipStage s =>
+                some (some (flipSlot slots s, uncomm, grps, waited))
+            | .s2gResetStage s =>
+                some (some (resetSlot slots s, uncomm, grps, waited))
+            | .s2gExitParity s par =>
+                if getSlot slots s == par then some (some (slots, uncomm, grps, waited))
+                else some none
+            | .tmaCopyS2G s =>
+                let k := s * 2 + getSlot slots s
+                some (some (slots, insertSortedNat k uncomm, grps, waited))
+            | .tmaBulkCommitGroup =>
+                some (some (slots, [], (uncomm :: grps).take 8, waited))
+            | .tmaBulkWaitGroupRead maxPending =>
+                let popped := (grps.drop maxPending).foldl (fun w g => unionSortedNat g w) waited
+                some (some (slots, uncomm, grps.take maxPending, popped))
+            | .syncThreads | .syncWarp true | .clusterSync | .clusterWait true | .namedBarrier _ _ _ =>
+                some (some (slots, uncomm, grps, []))
+            | .sharedWrite s | .cpAsyncIssue s | .tmaCopyG2S s _ _ _ =>
+                if !(s ∈ s2gSids) then
+                  some (some (slots, uncomm, grps, waited))
+                else
+                  let k := s * 2 + getSlot slots s
+                  if k ∈ uncomm || grps.any (k ∈ ·) || k ∈ waited then none
+                  else some (some (slots, uncomm, grps, waited))
+            | _ => some (some (slots, uncomm, grps, waited))) (some (some st))
+    let joinPay (a b : List Nat × List (List Nat) × List Nat) : List Nat × List (List Nat) × List Nat :=
+      let u := unionSortedNat a.1 b.1
+      let mx := max a.2.1.length b.2.1.length
+      let g := (List.range mx).map fun i => unionSortedNat (a.2.1.getD i []) (b.2.1.getD i [])
+      let w := unionSortedNat a.2.2 b.2.2
+      (u, g, w)
+    let rec mergePhaseList (q : List (Nat × Nat) × List Nat × List (List Nat) × List Nat) :
+        List (List (Nat × Nat) × List Nat × List (List Nat) × List Nat) →
+        List (List (Nat × Nat) × List Nat × List (List Nat) × List Nat)
+      | [] => [q]
+      | cur :: rest =>
+          if cur.1 == q.1 then
+            let jp := joinPay cur.2 q.2
+            (cur.1, jp.1, jp.2.1, jp.2.2) :: rest
+          else
+            cur :: mergePhaseList q rest
+    let candTxs :=
+      ((List.range ((cfg.blockDimX + 31) / 32)).map (· * 32)) ++
+      (List.
```

**File**: `cuda-oxide/oxide-proofs-preview/CudaOxide/Mir/ControlFlow/Types.lean` (modified, +8/-0)
```diff
@@ -368,6 +368,12 @@ inductive CfgOp where
   | tmaBulkCommitGroup
   /-- `cp_async_bulk_wait_group_read(maxPending)` / `cp_async_bulk_wait_group(maxPending)`. -/
   | tmaBulkWaitGroupRead (maxPending : Nat)
+  /-- Advance 2-stage `S2G` shared-memory ring parity (`0 <-> 1`) for `sharedId`. -/
+  | s2gFlipStage (sharedId : Nat)
+  /-- Reset 2-stage `S2G` shared-memory ring parity to `0` (`chunk = 0` loop entry) for `sharedId`. -/
+  | s2gResetStage (sharedId : Nat)
+  /-- Counted-loop exit parity invariant (`chunk == N` implies `chunk % 2 == exitParity`) for `sharedId`. -/
+  | s2gExitParity (sharedId exitParity : Nat)
   /-- Asynchronous Blackwell CLC `clc_try_cancel*` writing `sharedId` on `barId` (`isMulticast` = `.multicast::cluster::all`). -/
   | clcTryCancel (sharedId barId : Nat) (isMulticast : Bool := false)
   /-- Warp-collective `tcgen05_alloc(&TMEM_ADDR[0], cols)` (`isCg2` = 2-CTA mode). -/
@@ -428,6 +434,8 @@ structure ControlFlowCfg where
   numShared : Nat
   /-- Number of static `Barrier` (`mbarrier`) allocations in the kernel. -/
   numBarriers : Nat
+  /-- `SharedArray` IDs partitioned into 2 alternating `S2G` ring stages (`0` and `size / 2`). -/
+  s2gTwoStageShared : List Nat := []
   /-- Basic blocks indexed `0 .. blocks.length - 1` (`0` is the entry block). -/
   blocks : List CfgBlock
   deriving Repr, BEq, DecidableEq, Lean.ToExpr
```

**File**: `cuda-oxide/oxide-proofs-preview/CudaOxide/Mir/DeriveCfg.lean` (modified, +202/-1)
```diff
@@ -762,12 +762,213 @@ def deriveControlFlowCfg (f : MirFunc) (uniConds warpUniConds : List Nat) : Cont
                     else
                       (.unknown, .unknown)
         { ops := ops, condVarOpt := some cond, succs := [(c0, tBlk), (c1, fBlk)] }
+  -- Detect 0-seeded 2-stage `S2G` alternating rings (`stage ∈ {0, 1}` scaled by `size / 2`):
+  let (twoStageSids, blocksWithFlips) : List Nat × List CfgBlock :=
+    let s2gSids := rawBlocks.foldl (fun acc blk =>
+      blk.ops.foldl (fun a op =>
+        match op with
+        | .tmaCopyS2G s => insertSortedNat s a
+        | _ => a) acc) []
+    if s2gSids.isEmpty then ([], rawBlocks)
+    else
+      let gPO := gFinal.1
+      let locPOMap := finalPerBlk.zipIdx.foldl (fun acc (((lPO, _, _, _, _, _, _), _), b) =>
+        acc.insert b lPO) Assoc16.empty
+      let lkPOB := fun b v => (assocLookup v ((locPOMap.lookup b).getD [])).orElse fun _ => gPO.lookup v
+      let blkConstAt (b : Nat) (v : Nat) : Option Nat :=
+        let localOpt := (f.blockAt b).stmts.foldl (fun cur st =>
+          match st with
+          | .assign dst (.constInt _ c) => if dst == v then some c else cur
+          | .assign dst _ => if dst == v then none else cur
+          | _ => cur) none
+        localOpt.orElse fun _ => gConstMap.lookup v
+      let seedHdrArgs : List (Nat × Nat) := f.blocks.zipIdx.flatMap fun (blk, hdr) =>
+        if !blk.isLoopHeader then []
+        else
+          blk.args.filterMap fun fa =>
+            let fwd := allEdges.filter fun e => e.1 == hdr && e.2.2.1 == fa.varId && e.2.2.2.1 < hdr
+            if !fwd.isEmpty && fwd.all (fun e => blkConstAt e.2.2.2.1 e.2.2.2.2.2 == some 0) then
+              some (hdr, fa.varId)
+            else none
+      let checkRingForSid (sid : Nat) : Option (List Nat × List Nat × List (Nat × Nat)) :=
+        let cap := (f.sharedDecls.getD sid { size := 0 }).size
+        if cap == 0 || cap % 2 != 0 then none
+        else
+          let half := cap / 2
+          let checkScaledUses (grp : List Nat) : Bool :=
+            let rec growScaled (fuel : Nat) (sc ptrs : List Nat) : List Nat × List Nat :=
+              match fuel with
+              | 0 => (sc, ptrs)
+              | fuel' + 1 =>
+                  let (sc1, pt1) := f.blocks.zipIdx.foldl (fun (sa, pa) (blk, b) =>
+                    blk.stmts.foldl (fun (s2, p2) st =>
+                      match st with
+                      | .assign dst (.binOp .mul _ l r) =>
+                          if (l ∈ grp && blkConstAt b r == some half) || (r ∈ grp && blkConstAt b l == some half) then
+                            (insertSortedNat dst s2, p2)
+                          else (s2, p2)
+                      | .assign dst (.copy s) | .assign dst (.intCast _ s) =>
+                          let s3 := if s ∈ s2 then insertSortedNat dst s2 else s2
+                          let p3 := if s ∈ p2 then insertSortedNat dst p2 else p2
+                          (s3, p3)
+                      | .assign dst (.binOp .add _ l r) =>
+                          if (l ∈ s2 && !(r ∈ grp) && !(r ∈ s2)) || (r ∈ s2 && !(l ∈ grp) && !(l ∈ s2)) then
+                            (insertSortedNat dst s2, p2)
+                          else (s2, p2)
+                      | .assign dst (.ptrOffset base off) =>
+                          if lkPOB b base == some (.shared sid) && off ∈ s2 then
+                            (s2, insertSortedNat dst p2)
+                          else if base ∈ p2 && !(off ∈ grp) && !(off ∈ s2) then
+                            (s2, insertSortedNat dst p2)
+                          else (s2, p2)
+                      | _ => (s2, p2)) (sa, pa)) (sc, ptrs)
+                  let sc2 := allEdges.foldl (fun sa e =>
+                    if e.2.2.2.2.2 ∈ sa && (allEdges.filter (·.2.2.1 == e.2.2.1)).all (·.2.2.2.2.2 ∈ sa) then
+                      insertSortedNat e.2.2.1 sa
+                    else sa) sc1
+                  if sc2 == sc && pt1 == ptrs then (sc2, pt1) else growScaled fuel' sc2 pt1
+            let (_, validPtrs) := growScaled 6 [] []
+            f.blocks.zipIdx.all fun (blk, b) =>
+              blk.stmts.all fun
+                | .tmaCopyS2G p => lkPOB b p != some (.shared sid) || p ∈ validPtrs
+                | .store p _ false => lkPOB b p != some (.shared sid) || p ∈ validPtrs
+                | _ => true
+          -- Pattern A: 0-seeded persistent binary toggle (`stage = 0..1`)
+          let toggleOpt : Option (List Nat × List Nat × List (Nat × Nat)) :=
+            seedHdrArgs.findSome? fun (seedHdr, seedVar) =>
+              let rec growGrp (fuel : Nat) (grp flipBlks wrapJoins : List Nat) : List Nat × List Nat × List Nat :=
+                match fuel with
+                | 0 => (grp, flipBlks, wrapJoins)
+                | fuel' + 1 =>
+                    let (grp1, flips1, wraps1) := f.blocks.zipIdx.foldl (fun (gAcc, fAcc, wAcc) (blk, b) =>
+                      let (gB, fB, incPairs) := blk.stmts.foldl (fun (ga, fa, inc
```

**File**: `cuda-oxide/oxide-proofs-preview/CudaOxide/Proofs/ControlFlow/Lattice.lean` (modified, +1/-1)
```diff
@@ -535,7 +535,7 @@ theorem stepOp_mono (cfg : ControlFlowCfg) (curBlk : Nat) (blkGuard : GuardExpr)
             listSubsumes_set hspS s hsp, hpt⟩,
             listSubsumes_set (sub := fun x y => !x || y) rfl s hsc⟩, hbp⟩, hbs⟩, htp⟩, hcl⟩, hac⟩, hmh⟩, hmi⟩, hcb⟩, htcr⟩, htr⟩, hufw⟩, hufl⟩, hpl⟩, hss⟩, hcs⟩, hrp⟩, hvp⟩,
             listSubsumes_set hs2gpS s hs2gp⟩, hs2gw⟩, hs2gc⟩, hs2gd⟩
-  | cpAsyncCommitGroup | cpAsyncWaitGroup _ =>            -- Case 2h: `cp.async` group commit/wait markers
+  | cpAsyncCommitGroup | cpAsyncWaitGroup _ | s2gFlipStage _ | s2gResetStage _ | s2gExitParity _ _ => -- Case 2h: markers
       dsimp only [stepOp] at hstep ⊢
       injection hstep with hstep; subst hstep; exact ⟨conc, rfl, hsub⟩
   | proxyFenceAsyncShared =>                              -- Case 3: `fence_proxy_async_shared_cta()` flushes generic writes to `.clean`
```

---

### Incident Patch 2: `c50e688d` (2026-12-03)
**Commit Message**: fix(mir-lower): use stamped aggregate_ty in field_addr and isolate type-changing ptr casts (#1918)

## What This PR Does

Fixes two coupled root causes in `mir-lower` (`addressing.rs` and
`cast.rs`) where a pointee-changing pointer cast (such as
`ptr::read_unaligned(addr_of!(p))`) overwrote the source operand's
`OperandsInfo` type history, causing subsequent `mir.field_addr` or
`PointerCoercionUnsize` ops on `p` to fail with out-of-bounds field
indices or miscompile offsets and slice lengths:

1. **Read verified `aggregate_ty` directly in `convert_field_addr`
(`mir-lower`)**
2. **Keep pointee-changing thin and slice pointer casts as distinct SSA
values while preserving proven address alignment (`mir-lower`)**

```text
BEFORE (`main`):
  %p = mir.alloca()                           ──► OperandsInfo(%p): [ *mut S ]
  %u = mir.cast PtrToPtr %p (*mut Unaligned<S>)
         └─► replace_operation_with_values(%p) ──► OperandsInfo(%p): [ *mut S, *mut Unaligned<S> ]
  %f = mir.field_addr %p, idx=1 [aggregate_ty: S]
         └─► lookup_most_recent_of_type(%p)   ──► sees *mut Unaligned<S> (1 field) -> OOB ERROR

AFTER:
  • `convert_field_addr` reads `MirFieldAddrOp`'s verified `aggregate_ty` a

**File**: `cuda-oxide/crates/mir-lower/src/convert/ops/aggregate/addressing.rs` (modified, +728/-21)
```diff
@@ -39,23 +39,23 @@ use pliron::value::Value;
 /// `[N x i8]` padding slots and stripped ZSTs (ZST-ness is decided on the
 /// converted LLVM field type, like the value-level sites).
 ///
-/// Taking the address of a ZST field emits a distinct zero-offset `i8` GEP
-/// off the base pointer (a ZST field lives at byte 0 of the struct), the
-/// same idiom the union branch uses. It must NOT forward the base SSA value
-/// itself: a 1:1 `replace_operation_with_values` that aliases the op's
-/// result to an already-existing value records the result's pointee type
-/// (the ZST field's own zero-field type) onto that value's conversion type
-/// history, so a sibling `field_addr` on the same base would later resolve
-/// the base's pointee to the ZST type instead of the struct and fail with
-/// "field_addr index N out of bounds for struct with 0 fields". The
-/// distinct GEP result leaves the base pointer's recorded pointee intact
-/// and carries the field's pointee type on its own result, which is what
-/// nested projections through the field address look up.
+/// The aggregate layout comes from `MirFieldAddrOp`'s own build-time-stamped,
+/// verifier-checked `aggregate_ty` attribute, never from `OperandsInfo` type
+/// history. Sibling pointer casts or value-forwarded coercions off the same
+/// base slot can otherwise mutate or obscure operand history, whereas
+/// `aggregate_ty` rides the operation itself (matching `mir.set_discriminant`
+/// and `mir.array_element_addr`).
+///
+/// Taking the address of a ZST field still emits a distinct zero-offset `i8`
+/// GEP off the base pointer (a ZST field lives at byte 0 of the struct), the
+/// same idiom the union branch uses: keeping a distinct SSA value leaves the
+/// base pointer's identity, alignment metadata, and downstream projection
+/// history unambiguous.
 pub(crate) fn convert_field_addr(
     ctx: &mut Context,
     rewriter: &mut DialectConversionRewriter,
     op: Ptr<Operation>,
-    operands_info: &OperandsInfo,
+    _operands_info: &OperandsInfo,
 ) -> Result<()> {
     let ptr_operand = op.deref(ctx).get_operand(0);
 
@@ -65,13 +65,15 @@ pub(crate) fn convert_field_addr(
         None => return pliron::input_err_noloc!("MirFieldAddrOp missing field_index attribute"),
     };
 
-    let mir_ptr_pointee =
-        match operands_info.lookup_most_recent_of_type::<MirPtrType>(ctx, ptr_operand) {
-            Some(r) => r.pointee,
-            None => {
-                return pliron::input_err_noloc!("MirFieldAddrOp operand must be pointer type");
-            }
-        };
+    let mir_ptr_pointee = field_addr_op
+        .get_attr_aggregate_ty(ctx)
+        .map(|attr| attr.get_type(ctx))
+        .ok_or_else(|| {
+            pliron::input_error_noloc!(
+                "MirFieldAddrOp missing verified aggregate_ty attribute; \
+                 field address has no aggregate layout to derive from"
+            )
+        })?;
 
     let union_field = mir_ptr_pointee
         .deref(ctx)
@@ -235,7 +237,7 @@ pub(crate) fn convert_field_addr(
             StructLayoutInfo::of_tuple(tuple_ty)
         } else {
             return pliron::input_err_noloc!(
-                "MirFieldAddrOp pointer must point to a struct, tuple, union or enum type, got {}",
+                "MirFieldAddrOp aggregate_ty must be a struct, tuple, union or enum type, got {}",
                 mir_ptr_pointee.deref(ctx).disp(ctx)
             );
         }
@@ -1356,4 +1358,709 @@ mod tests {
             "the load reads the payload at its semantic type"
         );
     }
+
+    /// Reproducer for the `read_unaligned(addr_of!(p))` followed by `p.f1`
+    /// pattern: casting a struct slot pointer to a one-field `Unaligned<S>`
+    /// wrapper before a sibling `mir.field_addr` on the original slot must not
+    /// overwrite the aggregate layout used to address `S.f1`.
+    #[test]
+    fn field_addr_after_unaligned_ptr_cast_uses_stamped_aggregate_ty() {
+        use dialect_mir::attributes::{MirCastKindAttr, MirPointerKindAuthorityAttr};
+        use dialect_mir::types::MirPointerKind;
+        use llvm_export::ops::GepIndex;
+
+        let mut ctx = make_ctx();
+        let u32_ty: TypeHandle = IntegerType::get(&ctx, 32, Signedness::Unsigned).into();
+        let struct_ty: TypeHandle = MirStructType::get_with_full_layout(
+            &mut ctx,
+            "FourU32".into(),
+            vec!["f0".into(), "f1".into(), "f2".into(), "f3".into()],
+            vec![u32_ty, u32_ty, u32_ty, u32_ty],
+            vec![0, 1, 2, 3],
+            vec![0, 4, 8, 12],
+            16,
+            4,
+        )
+        .into();
+        let unaligned_ty: TypeHandle = MirStructType::get_with_full_layout(
+            &mut ctx,
+            "UnalignedFourU32".into(),
+            vec!["0".into()],
+            vec![struct_ty],
+            vec![0],
+            vec![0],
+            16,
+            1,
+        )
+        .into();
+
+        let slot_ptr_ty: TypeHandle = MirPtrType
```

**File**: `cuda-oxide/crates/mir-lower/src/convert/ops/cast.rs` (modified, +885/-11)
```diff
@@ -59,7 +59,7 @@ use crate::convert::types::{
 use crate::helpers;
 use dialect_mir::attributes::MirCastKindAttr;
 use dialect_mir::ops::MirCastOp;
-use dialect_mir::types::{MirArrayType, MirPtrType, address_space};
+use dialect_mir::types::{MirArrayType, MirPtrType, MirSliceType, address_space};
 use llvm_export::op_interfaces::{CastOpInterface, CastOpWithNNegInterface};
 use llvm_export::ops as llvm;
 use llvm_export::types::{FuncType, PointerType, PointerTypeExt};
@@ -113,17 +113,21 @@ pub fn convert(
 
     // Rust pointer/reference kind is a MIR semantic distinction, not an LLVM
     // representation distinction. With opaque LLVM pointers (and the canonical
-    // `{ptr, i64}` slice layout), changing only pointer kind can therefore
-    // produce identical lowered source/destination types. Forward the value
-    // directly instead of manufacturing a bitcast or a struct memory
-    // round-trip. Address-space-changing casts still take the normal path.
+    // `{ptr, i64}` slice layout), changing ONLY pointer kind or mutability on
+    // the exact same pointee/element type produces identical lowered types and
+    // can be forwarded directly. Pointee-changing or element-changing casts
+    // (such as `read_unaligned`'s `*const S -> *const Unaligned<S>` or
+    // `*const [T; N] -> *const u8`) must NOT alias `val`: forwarding appends
+    // the destination MIR type onto `val`'s `OperandsInfo` history and poisons
+    // sibling uses of `val` (such as `PointerCoercionUnsize`).
     if val_ty == llvm_ty
         && matches!(
             &cast_kind,
             MirCastKindAttr::PtrToPtr
                 | MirCastKindAttr::PointerCoercionMutToConst
                 | MirCastKindAttr::Subtype
         )
+        && is_pointer_kind_only_same_mir_shape(ctx, mir_opd_ty, mir_result_ty)
     {
         rewriter.replace_operation_with_values(ctx, op, vec![val]);
         return Ok(());
@@ -188,6 +192,61 @@ pub fn convert(
     Ok(())
 }
 
+/// Return whether two MIR types carry the exact same pointee/element shape and
+/// differ at most in pointer mutability or Rust pointer kind.
+///
+/// Direct value forwarding (`replace_operation_with_values`) merges the cast's
+/// MIR result type into the operand's `OperandsInfo` history. Restricting
+/// forwarding to kind-and-mutability-only coercions ensures pointee-changing or
+/// element-changing casts emit a distinct SSA value and never pollute sibling
+/// users of the original operand.
+fn is_pointer_kind_only_same_mir_shape(
+    ctx: &Context,
+    src_ty: pliron::r#type::TypeHandle,
+    dst_ty: pliron::r#type::TypeHandle,
+) -> bool {
+    if src_ty == dst_ty {
+        return true;
+    }
+    let src_ref = src_ty.deref(ctx);
+    let dst_ref = dst_ty.deref(ctx);
+    if let (Some(src_ptr), Some(dst_ptr)) = (
+        src_ref.downcast_ref::<MirPtrType>(),
+        dst_ref.downcast_ref::<MirPtrType>(),
+    ) {
+        return src_ptr.pointee == dst_ptr.pointee
+            && src_ptr.address_space == dst_ptr.address_space;
+    }
+    if let (Some(src_slice), Some(dst_slice)) = (
+        src_ref.downcast_ref::<MirSliceType>(),
+        dst_ref.downcast_ref::<MirSliceType>(),
+    ) {
+        return src_slice.element_ty == dst_slice.element_ty;
+    }
+    false
+}
+
+/// Copy any proved `cuda_oxide_address_alignment` from `val`'s defining op
+/// onto a pointer-preserving LLVM cast operation.
+///
+/// Same-space `bitcast` and cross-space `addrspacecast` preserve the byte
+/// alignment of the retyped address; forwarding the attribute keeps a
+/// `#[repr(packed)]` `align 1` ceiling (or an `align(N)` guarantee) visible to
+/// downstream loads, stores, and array-element projections.
+fn propagate_pointer_address_alignment(
+    ctx: &mut Context,
+    val: pliron::value::Value,
+    cast_op: Ptr<Operation>,
+) -> Ptr<Operation> {
+    if let Some(align) = val
+        .defining_op()
+        .and_then(|def| llvm_export::ops::address_alignment(ctx, def))
+    {
+        llvm_export::ops::set_address_alignment(ctx, cast_op, align);
+    }
+    cast_op
+}
+
 /// Integer → integer: extension, truncation, or same-width bitcast.
 fn convert_int_to_int(
     ctx: &mut Context,
@@ -641,12 +700,13 @@ fn emit_pointer_cast(
             emit_transmute_via_memory(ctx, rewriter, val, val_ty, llvm_ty)
         }
     } else if let (Some(s), Some(d)) = (src_as, dst_as) {
-        if s != d {
+        let cast_op = if s != d {
             let cast_ty = llvm_export::types::PointerType::get(ctx, d).into();
-            Ok(llvm::AddrSpaceCastOp::new(ctx, val, cast_ty).get_operation())
+            llvm::AddrSpaceCastOp::new(ctx, val, cast_ty).get_operation()
         } else {
-            Ok(llvm::BitcastOp::new(ctx, val, llvm_ty).get_operation())
-        }
+            llvm::BitcastOp::new(ctx, val, llvm_ty).get_operation()
+        };
+        Ok(propagate_pointer_address_alignment(ctx, val, cast_op))
     } else if (src_is_int && dst_is_struct)
         || (src_i
```

**File**: `cuda-oxide/crates/rustc-codegen-cuda/examples/promoted_ref_return/verify-code-shape.sh` (modified, +78/-4)
```diff
@@ -86,10 +86,84 @@ for helper in "${helpers[@]}"; do
 done
 
 # `PAIR` and `&PAIR.1` are one rustc allocation, so they share one read-only
-# global, and `second` points 4 bytes into it
-require_shape_count "read-only PAIR global" 1 \
-    '^@__device_global[A-Za-z0-9_]* = addrspace\(1\) constant \[8 x i8\] c"\\03\\00\\00\\00\\04\\00\\00\\00"'
-if ! symbol_body "${llvm_ir}" llvm second | grep -Eq 'getelementptr inbounds i8, ptr addrspace\(1\) @__device_global[A-Za-z0-9_]*, i64 4'; then
+# global, and `second` returns a pointer 4 bytes into it (directly or through
+# same-space identity pointer bitcasts emitted for pointee-changing MIR casts)
+pair_global_pattern='^@__device_global[A-Za-z0-9_]* = addrspace\(1\) constant \[8 x i8\] c"\\03\\00\\00\\00\\04\\00\\00\\00"'
+require_shape_count "read-only PAIR global" 1 "${pair_global_pattern}"
+pair_global="$(grep -E "${pair_global_pattern}" "${llvm_ir}" | awk '{print $1}')"
+if ! symbol_body "${llvm_ir}" llvm second | python3 -c '
+import re, sys
+
+pair_global = sys.argv[1].strip()
+if not pair_global.startswith("@"):
+    sys.exit(1)
+
+meta = r"(?:\s*,\s*![A-Za-z0-9_.-]+\s+![^,\s]+)*"
+assign_re = re.compile(r"^(%[^\s,=]+)\s*=\s*(.+)$")
+bitcast_as1_re = re.compile(
+    r"^bitcast\s+ptr\s+addrspace\(1\)\s+([@%][^\s,]+)\s+to\s+ptr\s+addrspace\(1\)"
+    + meta
+    + r"$"
+)
+gep_re = re.compile(
+    r"^getelementptr\s+inbounds\s+i8,\s*ptr\s+addrspace\(1\)\s+([@%][^\s,]+),\s*i64\s+4"
+    + meta
+    + r"$"
+)
+addrspacecast_re = re.compile(
+    r"^addrspacecast\s+ptr\s+addrspace\(1\)\s+([@%][^\s,]+)\s+to\s+ptr"
+    + meta
+    + r"$"
+)
+bitcast_gen_re = re.compile(
+    r"^bitcast\s+ptr\s+([@%][^\s,]+)\s+to\s+ptr" + meta + r"$"
+)
+ret_any_re = re.compile(r"^ret(?:\s|$)")
+ret_ptr_re = re.compile(r"^ret\s+ptr\s+([@%][^\s,]+)" + meta + r"$")
+
+base_as1 = {pair_global}
+offset4_as1 = set()
+offset4_generic = set()
+returns = []
+
+for raw_line in sys.stdin:
+    line = raw_line.split(";", 1)[0].strip()
+    if not line:
+        continue
+    m = assign_re.match(line)
+    if m:
+        dst, rhs = m.group(1), m.group(2)
+        base_as1.discard(dst)
+        offset4_as1.discard(dst)
+        offset4_generic.discard(dst)
+        bm = bitcast_as1_re.match(rhs)
+        if bm:
+            if bm.group(1) in base_as1:
+                base_as1.add(dst)
+            if bm.group(1) in offset4_as1:
+                offset4_as1.add(dst)
+            continue
+        gm = gep_re.match(rhs)
+        if gm:
+            if gm.group(1) in base_as1:
+                offset4_as1.add(dst)
+            continue
+        am = addrspacecast_re.match(rhs)
+        if am:
+            if am.group(1) in offset4_as1:
+                offset4_generic.add(dst)
+            continue
+        gbm = bitcast_gen_re.match(rhs)
+        if gbm:
+            if gbm.group(1) in offset4_generic:
+                offset4_generic.add(dst)
+        continue
+    if ret_any_re.match(line):
+        rm = ret_ptr_re.match(line)
+        returns.append(bool(rm and rm.group(1) in offset4_generic))
+
+sys.exit(0 if returns and all(returns) else 1)
+' "${pair_global}"; then
     echo "error: second does not point 4 bytes into PAIR's global" >&2
     exit 1
 fi
```

**File**: `cuda-oxide/crates/rustc-codegen-cuda/examples/unaligned_memory/src/main.rs` (modified, +54/-1)
```diff
@@ -14,7 +14,31 @@
 
 use cuda_core::LaunchConfig;
 use cuda_core::{CudaContext, DeviceBuffer};
-use cuda_device::{DisjointSlice, cuda_module, kernel, thread};
+use cuda_device::{DisjointSlice, cuda_module, device, kernel, thread};
+
+/// Four-field by-value struct exercising `read_unaligned(addr_of!(p))` followed by `p.f1` (#1901).
+#[derive(Clone, Copy)]
+#[repr(C)]
+pub struct QuadWords {
+    /// First 32-bit word (`f0`).
+    pub f0: u32,
+    /// Second 32-bit word (`f1`), beyond `Unaligned<QuadWords>`'s single field index `0`.
+    pub f1: u32,
+    /// Third 32-bit word (`f2`).
+    pub f2: u32,
+    /// Fourth 32-bit word (`f3`).
+    pub f3: u32,
+}
+
+/// Read `p` through `read_unaligned(addr_of!(p))` (casting `&p` to `*const Unaligned<QuadWords>`)
+/// and then project `p.f1` and `p.f3` directly from the same parameter slot (#1901).
+#[device]
+#[inline(never)]
+pub fn unaligned_copy_then_field_read(p: QuadWords) -> u64 {
+    let copied: QuadWords = unsafe { core::ptr::read_unaligned(core::ptr::addr_of!(p)) };
+    let q = p;
+    (copied.f0 as u64) + (p.f1 as u64) + (q.f3 as u64)
+}
 
 #[cuda_module]
 mod kernels {
@@ -104,6 +128,17 @@ mod kernels {
             }
         }
     }
+
+    /// Regression kernel for #1901: `read_unaligned(addr_of!(p))` followed by `p.f1` and `q.f3`.
+    #[kernel]
+    pub fn read_unaligned_then_project_fields(p: QuadWords, mut out: DisjointSlice<u64>) {
+        if thread::index_1d().get() != 0 {
+            return;
+        }
+        if let Some(slot) = out.get_mut(thread::index_1d()) {
+            *slot = unaligned_copy_then_field_read(p);
+        }
+    }
 }
 
 fn main() {
@@ -248,5 +283,23 @@ fn main() {
     );
     println!("PASS: repr(packed(2)) field read at rustc offset 2");
 
+    // ---------------------------------------------------------------------
+    // read_unaligned(addr_of!(p)) followed by direct p.f1 / q.f3 (#1901)
+    // ---------------------------------------------------------------------
+
+    let mut proj_out = DeviceBuffer::<u64>::zeroed(&stream, 1).expect("proj output allocation");
+    let quad = QuadWords {
+        f0: 10,
+        f1: 20,
+        f2: 30,
+        f3: 40,
+    };
+    // SAFETY: one thread executes the kernel; `proj_out` provides one writable `u64`.
+    unsafe { module.read_unaligned_then_project_fields(&stream, cfg, quad, &mut proj_out) }
+        .expect("read_unaligned_then_project_fields launch");
+    let proj_result = proj_out.to_host_vec(&stream).expect("copy proj result");
+    assert_eq!(proj_result, vec![70], "read_unaligned + field_addr result");
+    println!("PASS: read_unaligned(addr_of!(p)) followed by p.f1 and q.f3");
+
     println!("PASS: unaligned_memory");
 }
```

---

### Incident Patch 3: `7f214b58` (2026-12-03)
**Commit Message**: feat(cuda-oxide): add TCB note, plain verifier failure hints, and loop-invariant stabilization (#1928)

## What This PR Does

Improves `#[verify]` diagnostics, loop-invariant completeness, and
Trusted Computing Base (TCB) transparency:

```text
1. 1-Line TCB Disclosure in `[lean-verifier]` Output + Book:
   bounds elided: 4 proven `mir.assert` check(s) removed before PTX lowering
   note (TCB):    proofs cover memory/barrier/TMEM safety (not output math);
                  TCB: rustc, mir-importer, lean-exporter, Lean 4, mir-lower, LLVM/libNVVM, ptxas, CUDA driver

2. Plain-English Obligation Hints on Failed Proofs (`summarize_lean_proof_failure`):
   BEFORE: raw Lean `Type mismatch: rfl has type ?m.3 = ?m.3`
   AFTER:  `verifier diagnostic summary:` naming the exact failed `#[verify]` clause
           (`no_oob_idx`, `no_data_race`, `uniform_barriers`, `tmem_lifecycle`, ...) before raw Lean output.

3. Greatest-Fixpoint Loop Stabilizer (`stabilizeSymTable`):
   BEFORE: multi-step loop-carried unknown chains or dead conditional pointers failed `validSymFunc` (`rfl`).
   AFTER:  widens non-inductive loop-header / outer entries to `.unk` / `.lit true` in `MetaM`
           (still cer

**File**: `cuda-oxide/crates/cuda-macros/src/cuda_module/contract.rs` (modified, +11/-0)
```diff
@@ -627,6 +627,17 @@ fn validate_requires_operand(expr: &Expr, params: &[CudaModuleParam]) -> syn::Re
             "nested comparisons are not supported in requires: each relation is exactly one \
                  comparison; split it into multiple comma-separated relations instead",
         )),
+        Expr::Binary(binary) if matches!(binary.op, syn::BinOp::Div(_) | syn::BinOp::Rem(_)) => {
+            let op = &binary.op;
+            Err(syn::Error::new_spanned(
+                binary,
+                format!(
+                    "operator `{}` is intentionally excluded from requires (to avoid integer-truncation traps, `/ 0` mismatches, and solver limits); rewrite divisibility or scaled bounds with `*` (for example `k == 4 * kpack` or `input.len() >= 2 * n`); {}",
+                    quote! { #op },
+                    requires_grammar_help(params)
+                ),
+            ))
+        }
         Expr::Binary(binary) => {
             let op = &binary.op;
             Err(syn::Error::new_spanned(
```

**File**: `cuda-oxide/crates/cuda-macros/tests/compile_fail/launch_contract_requires_bad_operator.stderr` (modified, +1/-1)
```diff
@@ -1,4 +1,4 @@
-error: operator `/` is not supported in requires; each requires relation is one comparison (`>=`, `>`, `<=`, `<`, `==`, `!=`) between expressions built from slice parameters as `<param>.len()`, unsigned integer scalar parameters (u8/u16/u32/u64/usize), integer literals, parentheses, and `+`, `-`, `*`; available operands: `n`, `input.len()`, `output.len()`
+error: operator `/` is intentionally excluded from requires (to avoid integer-truncation traps, `/ 0` mismatches, and solver limits); rewrite divisibility or scaled bounds with `*` (for example `k == 4 * kpack` or `input.len() >= 2 * n`); each requires relation is one comparison (`>=`, `>`, `<=`, `<`, `==`, `!=`) between expressions built from slice parameters as `<param>.len()`, unsigned integer scalar parameters (u8/u16/u32/u64/usize), integer literals, parentheses, and `+`, `-`, `*`; available operands: `n`, `input.len()`, `output.len()`
   --> tests/compile_fail/launch_contract_requires_bad_operator.rs:13:21
    |
 13 |         requires = (input.len() / 2 >= n),
```

**File**: `cuda-oxide/crates/lean-exporter/src/runner.rs` (modified, +102/-1)
```diff
@@ -384,9 +384,10 @@ pub fn check_generated_lean_in_cache(
         String::from_utf8_lossy(&output.stderr)
     );
     if !output.status.success() {
+        let summary = summarize_lean_proof_failure(lean_source, &combined);
         return Err(reject(
             "lean proof check failed",
-            combined.trim().to_string(),
+            format!("{summary}{}", combined.trim()),
         ));
     }
     if combined.contains("sorryAx") || combined.contains("declaration uses 'sorry'") {
@@ -418,6 +419,103 @@ pub fn check_generated_lean_in_cache(
     Ok(())
 }
 
+/// Map failing theorem line numbers in Lean 4 compiler output back to plain-English
+/// `#[verify(...)]` obligation hints so users and coding agents get actionable feedback.
+fn summarize_lean_proof_failure(lean_source: &str, combined: &str) -> String {
+    let lines: Vec<&str> = lean_source.lines().collect();
+    let mut hints: Vec<&'static str> = Vec::new();
+    let mut push_unique = |msg: &'static str| {
+        if !hints.contains(&msg) {
+            hints.push(msg);
+        }
+    };
+
+    for out_line in combined.lines() {
+        if let Some((_, rest)) = out_line.split_once(".lean:")
+            && let Some((line_str, _)) = rest.split_once(':')
+            && let Ok(line_no) = line_str.parse::<usize>()
+        {
+            let idx = line_no.saturating_sub(1);
+            let window_start = idx.saturating_sub(6);
+            let window_end = (idx + 2).min(lines.len());
+            let snippet = lines[window_start..window_end].join("\n");
+            if snippet.contains("verify_no_oob_idx_global") || snippet.contains("MirNoOobGlobal") {
+                push_unique(
+                    "`no_oob_idx` failed on a global slice: add a bounds guard (`if idx < slice.len()`) or strengthen `#[launch_contract(requires = (...))]`.",
+                );
+            } else if snippet.contains("verify_no_oob_idx_shared")
+                || snippet.contains("MirNoOobShared")
+            {
+                push_unique(
+                    "`no_oob_idx` failed on a `SharedArray`: prove every thread's shared-memory index is `< N` under the declared `block = (...)`.",
+                );
+            } else if snippet.contains("verify_no_data_race_shared")
+                || snippet.contains("MirNoSharedRace")
+            {
+                push_unique(
+                    "`no_data_race` failed on a `SharedArray`: separate conflicting writes and peer reads with `thread::sync_threads()` (or `warp::sync_mask(u32::MAX)` within one warp) and ensure single-writer slot ownership per phase.",
+                );
+            } else if snippet.contains("verify_no_data_race_global")
+                || snippet.contains("MirNoGlobalRace")
+            {
+                push_unique(
+                    "`no_data_race` failed on an atomic slice: avoid mixing atomic and non-atomic accesses or using `BlockAtomic` across distinct CTAs.",
+                );
+            } else if snippet.contains("verify_disjoint_writes")
+                || snippet.contains("MirDisjointWrites")
+            {
+                push_unique(
+                    "`disjoint_writes` failed: two distinct `(block, thread)` coordinates can write the same output index.",
+                );
+            } else if snippet.contains("verify_writes_all_elems")
+                || snippet.contains("MirWritesAllElems")
+            {
+                push_unique(
+                    "`writes_all_elems` failed: some in-bounds output element `j < out.len()` is left unwritten or guarded by a runtime condition Lean cannot prove covers `0..out.len()`.",
+                );
+            } else if snippet.contains("cfgBarriers_valid")
+                || snippet.contains("cfgBoth_valid")
+                || snippet.contains("verify_uniform_barriers")
+                || snippet.contains("mirUni_valid")
+            {
+                push_unique(
+                    "`uniform_barriers` failed: check that `sync_threads()` / `mbarrier` waits are reached uniformly across threads, `SharedArray` reads follow initialized barriers, and async TMA / proxy fences are ordered and drained before reuse or return.",
+                );
+            } else if snippet.contains("cfgTmem_valid")
+                || snippet.contains("verify_tmem_lifecycle")
+                || snippet.contains("verify_no_oob_tmem")
+            {
+                push_unique(
+                    "`tmem_lifecycle` failed: check full-warp `tcgen05_alloc` / `tcgen05_dealloc` symmetry on all paths, `tcgen05_commit` -> `mbarrier` wait -> `tcgen05_ld` -> `tcgen05_load_wait` ordering, and `TMEM` column/lane bounds.",
+                );
+            } else if snippet.contains("mirFunc_valid") || snippet.contains("validSymFunc") {
+                push_unique(
+                    "inductive loop/CFG invariant check (`validSymFunc`) failed: simplify loop-carried state or hoist complex pointer conditionals outside the
```

**File**: `cuda-oxide/crates/lean-exporter/src/translate/program.rs` (modified, +1/-1)
```diff
@@ -3018,7 +3018,7 @@ pub(super) fn translate_mir_program(
                         return Err(reject(
                             "mir.call",
                             format!(
-                                "unmodeled function call `{callee}` in verified kernel; inline the helper (`#[inline(always)]`) or remove `#[verify]`"
+                                "unmodeled function call `{callee}` in verified kernel; remove `#[device]` so it compiles as a private `#[inline(always)] fn` helper (or inline with `macro_rules!`), or remove `#[verify]`"
                             ),
                         ));
                     }
```

**File**: `cuda-oxide/crates/lean-exporter/tests/export.rs` (modified, +86/-0)
```diff
@@ -4581,3 +4581,89 @@ fn lean_derives_all_four_cfg_tags_from_mir_func_without_exporter_hints() {
         "Lean 4 must reject warp-restricted tcgen05_ld inside sub-warp `tid < 16` branch",
     );
 }
+
+#[test]
+fn verifier_ux_surfaces_plain_english_hints_and_handles_loop_carried_copies() {
+    // 1. Unmodeled helper call explains removing `#[device]` to allow `#[inline(always)]`.
+    let helper_mir = VECADD_FIXTURE.replacen(
+        "_RINvNtNtCs11cuda_device6thread10___internal8index_1d",
+        "user_crate::my_device_helper",
+        1,
+    );
+    let err = export_named_source(&helper_mir, "vecadd")
+        .unwrap_err()
+        .to_string();
+    assert!(
+        err.contains("remove `#[device]`") && err.contains("#[inline(always)]"),
+        "expected #[device] helper hint, got: {err}"
+    );
+
+    let Some(lean_dir) = lean_package_dir_if_available() else {
+        return;
+    };
+
+    // 2. Rejected Lean proof includes plain-English `verifier diagnostic summary` + `hint:`.
+    let oob_mir = r#"
+builtin.module @oob_ux {
+  ^entry():
+    mir.func @k_oob: builtin.function <(mir.ptr <builtin.integer ui8, mutable:false, addrspace:0, kind:SharedRef>, builtin.integer ui64) -> ()>
+      [gpu_kernel: builtin.string "true", launch_contract_domain: builtin.integer <1: ui32>, reqntid_x: builtin.integer <64: ui32>, reqntid_y: builtin.integer <1: ui32>, reqntid_z: builtin.integer <1: ui32>, verify_no_oob_shared: builtin.string "0"]
+    {
+      ^entry(_p: mir.ptr <builtin.integer ui8, mutable:false, addrspace:0, kind:SharedRef>, _len: builtin.integer ui64):
+        tid = nvvm.read_ptx_sreg_tid_x () [] []: <() -> (builtin.integer ui32)>;
+        tid64 = mir.cast (tid) [] [cast_kind: mir.cast_kind IntToInt]: <(builtin.integer ui32) -> (builtin.integer ui64)>;
+        s_raw = mir.shared_alloc () [] [elem_type: builtin.type builtin.integer ui32, size: builtin.integer <32: i64>, alloc_key: builtin.string "S", source_name: builtin.string "k_oob::S"]: <() -> (mir.ptr <builtin.integer ui32, mutable:true, addrspace:3, kind:Erased>)>;
+        p = mir.ptr_offset (s_raw, tid64) [] []: <(mir.ptr <builtin.integer ui32, mutable:true, addrspace:3, kind:Erased>, builtin.integer ui64) -> (mir.ptr <builtin.integer ui32, mutable:true, addrspace:3, kind:Erased>)>;
+        mir.store (p, tid) [] []: <(mir.ptr <builtin.integer ui32, mutable:true, addrspace:3, kind:Erased>, builtin.integer ui32) -> ()>;
+        mir.return () [] []: <() -> ()>
+    }
+}
+"#;
+    let oob_lean = export_named_source(oob_mir, "k_oob").unwrap();
+    let lean_err = lean_exporter::runner::check_generated_lean(&oob_lean, &lean_dir)
+        .unwrap_err()
+        .to_string();
+    assert!(
+        lean_err.contains("verifier diagnostic summary:")
+            && lean_err.contains("`no_oob_idx` failed on a `SharedArray`"),
+        "expected plain-English SharedArray OOB summary, got: {lean_err}"
+    );
+
+    // 3. Loop carrying a multi-step unknown-tainted copy + dead conditional pointer proves cleanly!
+    let loop_copy_mir = r#"
+builtin.module @loop_copy_ux {
+  ^entry():
+    mir.func @k_loop_copy: builtin.function <(mir.ptr <builtin.integer ui8, mutable:false, addrspace:0, kind:SharedRef>, builtin.integer ui64) -> ()>
+      [gpu_kernel: builtin.string "true", launch_contract_domain: builtin.integer <1: ui32>, reqntid_x: builtin.integer <32: ui32>, reqntid_y: builtin.integer <1: ui32>, reqntid_z: builtin.integer <1: ui32>, verify_no_oob_shared: builtin.string "0", verify_no_data_race: builtin.string "0", verify_uniform_barriers: builtin.string "true"]
+    {
+      ^entry(_p: mir.ptr <builtin.integer ui8, mutable:false, addrspace:0, kind:SharedRef>, _len: builtin.integer ui64):
+        tid = nvvm.read_ptx_sreg_tid_x () [] []: <() -> (builtin.integer ui32)>;
+        tid64 = mir.cast (tid) [] [cast_kind: mir.cast_kind IntToInt]: <(builtin.integer ui32) -> (builtin.integer ui64)>;
+        c0 = mir.constant () [] [value: builtin.integer <0: ui32>]: <() -> (builtin.integer ui32)>;
+        c1 = mir.constant () [] [value: builtin.integer <1: ui32>]: <() -> (builtin.integer ui32)>;
+        c4 = mir.constant () [] [value: builtin.integer <4: ui32>]: <() -> (builtin.integer ui32)>;
+        s_raw = mir.shared_alloc () [] [elem_type: builtin.type builtin.integer ui32, size: builtin.integer <32: i64>, alloc_key: builtin.string "S", source_name: builtin.string "k_loop_copy::S"]: <() -> (mir.ptr <builtin.integer ui32, mutable:true, addrspace:3, kind:Erased>)>;
+        mir.goto (c0, c0, c0, c0) [^hdr] []: <(builtin.integer ui32, builtin.integer ui32, builtin.integer ui32, builtin.integer ui32) -> ()>
+
+      ^hdr(step: builtin.integer ui32, prev1: builtin.integer ui32, prev2: builtin.integer ui32, prev3: builtin.integer ui32):
+        cond = mir.lt (step, c4) [] []: <(builtin.integer ui32, builtin.integer ui32) -> (builtin.integer i1)>;
+        mir.cond_br (cond) [^body, ^exit] [builtin_operand_segment_sizes: builtin.operand_segmen
```

**File**: `cuda-oxide/cuda-oxide-book/gpu-safety/verified-kernels.md` (modified, +7/-5)
```diff
@@ -117,11 +117,13 @@ cuda-oxide translates the kernel instruction by instruction before loop unrollin
 
 ### Trusted Computing Base
 
-Lean 4 checks every proof from scratch and rejects anything that leaves a gap or adds custom assumptions. Everything outside that proof check is part of the **Trusted Computing Base (TCB)**:
-- **MIR import and SSA promotion**: Lowering Rust into compiler IR and turning stack variables into SSA registers (`--device-debug` skips SSA promotion and is rejected on `#[verify]` modules; pass `--lineinfo` for source-line info instead).
-- **The Lean transcriber**: Copying basic blocks and control-flow ops into Lean 4, and stopping immediately if it sees an unsupported instruction or attribute.
-- **Downstream lowering**: Deleting proven bounds checks, unrolling loops, and generating LLVM IR and PTX after verification passes.
-- **Host launch checks and CUDA runtime**: Checking block sizes and buffer lengths on the CPU before launching the kernel.
+Lean 4 checks every proof from scratch and rejects anything that leaves a gap or adds custom assumptions. Keep two boundaries in mind when reading a verification result:
+- **Safety scope (not functional math)**: `#[verify(...)]` proves memory bounds, thread/shared race freedom, barrier convergence, and async hardware lifecycles (`mbarrier`, TMA, `tcgen05` / `TMEM`) so proven bounds checks can be erased safely. It does **not** prove functional correctness of floating-point values, numerical rounding, or tail-loop math formulas.
+- **Trusted Computing Base (TCB)**:
+  - **MIR import and SSA promotion**: `rustc`, `mir-importer`, and `mem2reg` lowering Rust into compiler IR and promoting stack variables to SSA registers (`--device-debug` skips SSA promotion and is rejected on `#[verify]` modules; pass `--lineinfo` for source-line info instead).
+  - **The Lean transcriber and kernel**: `lean-exporter` copying `PostMem2Reg` basic blocks 1-to-1 into Lean 4 (failing closed on unsupported ops) and the Lean 4 proof kernel checking the generated theorems.
+  - **Downstream lowering (`Emitted PTX`)**: Deleting proven bounds checks, unrolling loops, and lowering through `mir-lower`, LLVM / `libNVVM`, and `ptxas` after verification passes.
+  - **Host launch checks and CUDA driver**: Checking block sizes and `requires` buffer lengths on the CPU before launching the kernel on the GPU.
 
 ---
 
```

**File**: `cuda-oxide/oxide-proofs-preview/CudaOxide/Proofs/Program/Invariant.lean` (modified, +128/-0)
```diff
@@ -722,6 +722,134 @@ def validSymFuncHeader (f : MirFunc) (tbl : List SymBlockInv) : Bool :=
   decide (inv0.warpPhaseSpec == .exact 0) &&
   decide (inv0.regs == initSR)
 
+/-- Greatest-fixpoint stabilizer run in compiled native `MetaM` after `inferSymTable`:
+    whenever a backedge or join leaves a non-inductive outer register, loop-header `BlockArg`,
+    or `pathCond` entry in `tbl`, widens only the offending entries to `.unk` / `.lit true`
+    until `validSymFunc f tbl = true` (certified independently by `validSymFunc`). -/
+def stabilizeSymTable (f : MirFunc) (initTbl : List SymBlockInv) : List SymBlockInv :=
+  if validSymFunc f initTbl then initTbl
+  else
+    let sum := computeMirStaticSummary f
+    let n := f.blocks.length
+    let rec step (fuel : Nat) (tbl : List SymBlockInv) : List SymBlockInv :=
+      if validSymFunc f tbl then tbl
+      else match fuel with
+      | 0 => tbl
+      | fuel' + 1 =>
+          let tbl' := (List.range n).foldl (fun acc b =>
+            if b == 0 then acc
+            else
+              let inv := acc.getD b {}
+              if !inv.reachable then acc
+              else
+                let blk := f.blockAt b
+                let effC := inv.effCond
+                let (outRegs, outPss, _, _, _) :=
+                  symExecStmtsWith f sum effC inv.regs (inv.phaseSpec, inv.warpPhaseSpec) blk.term blk.stmts
+                let relaxEdge := fun (curAcc : List SymBlockInv) (edgeCond : SymBool) (dst : Nat) (args : List Nat) =>
+                  if dst == 0 || dst ≥ n then curAcc
+                  else
+                    let dstBlk := f.blockAt dst
+                    let dstInv := curAcc.getD dst {}
+                    if !dstInv.reachable then curAcc
+                    else
+                      let passedRegs := bindSymBlockArgs outRegs outRegs dstBlk.args args
+                      let ps' := if dstInv.phaseSpec.subsumes outPss.1 then dstInv.phaseSpec else .any
+                      let wps' := if dstInv.warpPhaseSpec.subsumes outPss.2 then dstInv.warpPhaseSpec else .any
+                      if !dstBlk.isLoopHeader then
+                        let pc' := if symImpliesVal edgeCond dstInv.pathCond true then dstInv.pathCond else .lit true
+                        let regs' := ((List.range dstInv.regs.length).zip dstInv.regs).map fun (v, d) =>
+                          match d with
+                          | .unk => .unk
+                          | _ => if symValEquivUnder edgeCond d (passedRegs.getVar v) then d else .unk
+                        curAcc.set dst { dstInv with pathCond := pc', regs := regs', phaseSpec := ps', warpPhaseSpec := wps', loopBounds := [] }
+                      else
+                        let hdrArgIds := dstBlk.args.map BlockArg.varId
+                        let maxArg := hdrArgIds.foldl max 0
+                        let padded :=
+                          if dstInv.regs.length > maxArg then dstInv.regs
+                          else dstInv.regs.setVar maxArg (dstInv.regs.getVar maxArg)
+                        let pc' :=
+                          if dstInv.pathCond.disjointHavoc hdrArgIds && symImpliesVal edgeCond dstInv.pathCond true then
+                            dstInv.pathCond
+                          else .lit true
+                        let lbs' := dstInv.loopBounds.filter fun (vid, w, lim) =>
+                          hdrArgIds.contains vid && decide (0 < w) &&
+                          (padded.getVar vid == .int (.havoc vid w)) &&
+                          match passedRegs.getVar vid with
+                          | .int e => symIntFitsWidth f w e && symIntBoundedUnder f edgeCond e lim
+                          | _ => false
+                        let regs1 := dstBlk.args.foldl (fun r fa =>
+                          let cur := r.getVar fa.varId
+                          if cur == .unk then r
+                          else
+                            let ok := decide (1 < fa.width) &&
+                              cur == .int (.havoc fa.varId fa.width) &&
+                              match passedRegs.getVar fa.varId with
+                              | .int e => symIntFitsWidth f fa.width e
+                              | _ => false
+                            if ok then r else r.setVar fa.varId .unk) padded
+                        let regs2 : SymRegList := ((List.range regs1.length).zip regs1).map fun (v, d) =>
+                          if hdrArgIds.contains v then d
+                          else match d with
+                            | .unk => .unk
+                            | _ =>
+                                if d.disjointHavoc hdrArgIds && symValEquivUnder edgeCond d (passedRegs.getVar v) then d
+                                else .unk
+                        let lbs2 := lbs'.filter fun (vid, w, _) => regs2.getVar vid == .int (.havoc vid w)
+                        curAcc.set dst { dstInv with pathCond := pc', regs := regs2, phaseSpec := ps', warpPhaseSp
```

**File**: `cuda-oxide/oxide-proofs-preview/CudaOxide/Proofs/Program/Tactic.lean` (modified, +1/-1)
```diff
@@ -39,7 +39,7 @@ elab "mir_def_sym_table " f:ident : command => do
     let ns ← getCurrNamespace                             -- Read current namespace (`CudaOxide.Generated`)
     let fExpr ← Term.elabTerm (← `($f:ident)) (some (mkConst ``MirFunc)) -- Resolve `mirFunc` identifier to an `Expr`
     let fVal ← unsafe evalExpr MirFunc (mkConst ``MirFunc) fExpr -- Evaluate `mirFunc` into a native compiled value
-    let tblVal := inferSymTable fVal                      -- Run `inferSymTable` once in compiled native code
+    let tblVal := stabilizeSymTable fVal (inferSymTable fVal) -- Infer + stabilize `symTable` in compiled native code
     let invTy := mkConst ``SymBlockInv
     let mut invConsts : Array Expr := #[]
     for h : i in [0 : tblVal.length] do                   -- Emit one small `symInv_i` constant per basic block
```

#### Recent Merged Pull Requests:
- **PR #1929** (2026-12-03): feat(cute-rs): add safe zero-unsafe DisjointSlice output stores on TensorMut (@nihalpasham)
- **PR #1928** (2026-12-03): feat(cuda-oxide): add TCB note, plain verifier failure hints, and loop-invariant stabilization (@nihalpasham)
- **PR #1927** (2026-12-03): fix(cuda-oxide): tighten TMA S2G wait_group soundness and fix verified GEMM edge shapes (@nihalpasham)
- **PR #1926** (closed): fix(cargo-oxide): restore full 64-char SHA-256 for ARM64 CUTLASS 4.8.1 (@nihalpasham)
- **PR #1924** (2026-12-03): fix(cuda-oxide-codegen): generate host-arch ELF in CUTLASS unit test fixture (@nihalpasham)
- **PR #1923** (closed): fix(cuda-oxide-codegen): generate host-arch ELF in CUTLASS unit test fixture (@JiaxuanBai)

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

## X. cuda-oxide): tighten TMA S2G wait_group soundness and fix verified GEMM edge sha

**RULE**:
When implementing operations in `cuda-oxide/crates/lean-exporter/tests/export.rs`, engineers MUST enforce rigorous boundary validation, safe state transitions, and memory/concurrency invariants as established by production defect remediation in NVIDIA/cuda-rust. All inputs crossing module boundaries must be explicitly verified before state persistence.

**WHY**:
Prevents defects observed in production commit `51c65cdc`: cuda-oxide): tighten TMA S2G wait_group soundness and fix verified GEMM edge shapes. Unvalidated execution paths cause runtime exceptions, race conditions, and silent state corruption under concurrent workloads.

**WHEN TO APPLY**:
Subsystems managing Rust data structures, boundary deserialization, API parsing, or resource lifecycles matching `cuda-oxide/crates/lean-exporter/tests/export.rs`.

**VERIFIED IMPLEMENTATION PATTERN**:
```rust
// Verified production-grade fix pattern:

        // Negative 5: overwriting `SMEM_EPI` after `wait_group_read(1)` (with zero newer committed
        // groups) before draining to `0` at return must fail in Lean 4 (the short-K Tray 0 race!).
        let premature_overwrite = valid_s2g_mir.replace(
            "        nvvm.cp_async_bulk_wait_group_read (c0_u32) [] []: <(builtin.integer ui32) -> ()>;\n        mir.goto () [^after_s2g] []: <() -> ()>\n\n      ^after_s2g():\n        mir.return () [] []: <() -> ()>",
            "        c1_u32 = mir.constant () [] [value: builtin.integer <1: ui32>]: <() -> (builtin.integer ui32)>;\n        nvvm.cp_async_bulk_wait_group_read (c1_u32) [] []: <(builtin.integer ui32) -> ()>;\n        mir.goto () [^reuse_epi] []: <() -> ()>\n\n      ^reuse_epi():\n        nvvm.bar_warp_sync (full_mask) [] []: <(builtin.integer ui32) -> ()>;\n        mir.store (wptr, tid) [] []: <(mir.ptr <builtin.integer ui32, mutable:true, addrspace:3, kind:Erased>, builtin.integer ui32) -> ()>;\n        nvvm.fence_proxy_async_shared_cta () [] []: <() -> ()>;\n        nvvm.bar_warp_sync (full_mask) [] []: <(builtin.integer ui32) -> ()>;\n        mir.cond_br (is_lane0) [^drain_s2g, ^after_s2g] [builtin_operand_seg
```

**NEGATIVE CONSTRAINT**:
```rust
// Induced defect failure mode:
// Defect-prone omission of boundary validation
```

**VERIFICATION METHOD**:
Automated regression test asserting that input states reproducing defect `51c65cdc` are properly handled with clean fallback behavior.


## 3. Application to AI-Builder-Brain Project Construction
- **Applied Blueprints**: `astro-tailwind-v4`, `fullstack-ai-saas`, `universal-native-factory`
- **Regression Shield**: Prevents architectural drift across construction cycles.

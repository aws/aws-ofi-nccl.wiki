## Runtime Configurations

<table>
   <thead>
      <th>Parameter</th>
      <th>Description</th>
      <th>Type</th>
      <th>Accepted Value</th>
   </thead>
   <tr>
      <td><code>OFI_NCCL_USE_IPV6_TCP</code></td>
      <td>Allow using endpoints with IPv6 addressing format for TCP provider. Users can specify to use a preferred libfabric provider with `FI_PROVIDER` environment variable.</td>
      <td>Boolean</td>
      <td>0/1 (Default: 0)</td>
   </tr>
   <tr>
      <td><code>OFI_NCCL_EXCLUDE_TCP_IF</code></td>
      <td>List of interface names to be filtered out for TCP provider. Users can specify to use a preferred libfabric provider with `FI_PROVIDER` environment variable.</td>
      <td>String</td>
      <td>Comma-separated list of interface names (Default: "lo,docker0")</td>
   </tr>
   <tr>
      <td><code>OFI_NCCL_GDR_FLUSH_DISABLE</code></td>
      <td>Disable flush operation when using GPUDirect.</td>
      <td>Boolean</td>
      <td>0/1 (Default: 0)</td>
   </tr>
   <tr>
      <td><code>OFI_NCCL_DISABLE_DMABUF</code></td>
      <td>Disable DMABUF Support</td>
      <td>Boolean</td>
      <td>0/1 (Default 0)</td>
   </tr>
   <tr>
      <td><code>OFI_NCCL_NIC_DUP_CONNS</code></td>
      <td>Set number of NIC connections. This is used to increase hardware utilization. Applicable for P3Dn when using less number of GPUs than 8..</td>
      <td>Integer</td>
      <td>x, to set x number of connections. Only overridden for greater than 0 values (Default: 0)</td>
   </tr>
   <tr>
      <td><code>OFI_NCCL_CUDA_FLUSH_ENABLE</code></td>
      <td>When using GPUDirect use the cudaDeviceFlushGPUDirectRDMAWrites to
      enforce data consistency at the receiving GPU. Requires CUDA 11.3 or
      later. Note that this function only provides a GPU memory fence and
      requires that data has already been delivered to GPU memory. Some
      networks and PCIe configurations require an additional network-level
      flush that is not provided by this option.</td>
      <td>Boolean</td>
      <td>0/1 (Default: 0)</td>
   </tr>
   <tr>
      <td><code>OFI_NCCL_CQ_READ_COUNT</code></td>
      <td>Adjust the maximum number of completion entries that will
      be read in a single Libfabric polling loop.  In general, users
      should not have to adjust this value.  An array of completion
      queue entry structures is created on the stack, so large (over
      16-32) values of this parameter may cause stack overflows.</td>
      <td>Integer</td>
      <td>Default: 4</td>
   </tr>
   <tr>
      <td><code>OFI_NCCL_PROTOCOL</code></td>
      <td>Protocol to use for send/recv operations. Valid options are SENDRECV and RDMA. Default to a nonsense name, as protocol selection is based on rail config and system support. The SENDRECV implementation uses the Libfabric tagged send/recv interface and will give the best performance on hardware that implements tagged sends natively, and likely most Libfabric implementations that include an eager send optimization for GPU buffers. The RDMA option implements a sender-managed receive queue using RDMA write operations and supports multi-rail channels per GPU. The RDMA protocol is likely to work better than SENDRECV on networks that do not have an eager optimization or that have multiple NICs per GPU.</td>
      <td>String</td>
      <td>Default: default</td>
   </tr>
   <tr>
      <td><code>OFI_NCCL_MIN_STRIPE_SIZE</code></td>
      <td>Adjust the maximum size of `RDMA` protocol messages that are
      assigned to multi-rail channels in round-robin mode. Messages larger
      than the threshold are multiplexed over all channels to increase
      network throughput. In general, users should not have to adjust this
      value. A very small threshold may cause the `RDMA` protocol
      initialization fail since RDMA protocol control messages
      shall not be multiplexed.</td>
      <td>Integer</td>
      <td>Default: 128KiB (512KiB on p7-verarubin and p7n-verarubin instances, since v1.23.1)</td>
   </tr>
   <tr>
      <td><code>OFI_NCCL_NET_LATENCY</code></td>
      <td>Internode network latency in us reported to NCCL.</td>
      <td>Float</td>
      <td>Any non-negative float value. Default: 0.0</td>
   </tr>
   <tr>
      <td><code>OFI_NCCL_EAGER_MAX_SIZE</code></td>
      <td>Eager message size limit when using RDMA protocol. Message sizes greater than
      this limit will always be sent using RDMA write instead of eagerly. By default, eager mode is disabled </td>
      <td>Integer</td>
      <td>Default: -1, indicating eager mode is disabled. Setting to any non-negative integer <= ROUND_ROBIN_THRESHOLD, like 8192, will enable eager mode, and limit eager mode to only messages with size less than OFI_NCCL_EAGER_MAX_SIZE.
      <br><br><strong>v1.22.0 change:</strong> Default changed from 8192 to -1, disabling the eager message path by default.
      <br><br><strong>v1.20.0 change:</strong> Multi-receive is now always enabled regardless of this setting. Previously, setting this to -1 was required to enable multi-receive support. The eager send size is now auto-detected based on libfabric provider capabilities.
      </td>
   </tr>
   <tr>
      <td><code>OFI_NCCL_DISABLE_GDR_REQUIRED_CHECK</code></td>
      <td>Disable the check for required GDR support on EC2 instances. When this check
      is disabled, the plugin can be used without GDR support even on platforms
      that support GDR (P4d and later). By default, the plugin performs the check.</td>
      <td>Boolean</td>
      <td>0/1 (Default: 0)</td>
   </tr>
   <tr>
      <td><code>OFI_NCCL_MR_KEY_SIZE</code></td>
      <td>Specify the memory registration key size in bytes when using a libfabric provider
      that supports application-selected memory registration keys.</td>
      <td>Integer</td>
      <td>Default: 2</td>
   </tr>
   <tr>
      <td><code>OFI_NCCL_MR_CACHE_DISABLE</code></td>
      <td>Disable the MR cache. The MR cache is used to keep track of registered memory
      regions, so that calling regMr() on the same buffer (address and size), will quickly
      return a previously globally registered MR on that buffer, avoiding redundant (and
      expensive) registrations with the underlying device. Disabling the MR cache will make
      all calls to regMR() result in a registration with the device, so it may cause a
      significant performance degradation.</td>
      <td>Boolean</td>
      <td>0/1 (Default: 0)</td>
   </tr>
   <tr>
      <td><code>OFI_NCCL_DISABLE_NATIVE_RDMA_CHECK</code></td>
      <td>On AWS platforms the plugin checks for native RDMA write support when using the
      RDMA protocol. This variable can disable this check to allow using the RDMA protocol
      even on platforms where native RDMA write is not supported (or cannot be verified
      to be supported).</td>
      <td>Boolean</td>
      <td>0/1 (Default: 0)</td>
   </tr>
   <tr>
      <td><code>OFI_NCCL_DISABLE_GDR_REQUIRED_CHECK</code></td>
      <td>Disable the check for required GDR support on AWS instances. When this check is
      disabled, the plugin can be used without GDR support even on platforms that support
      GDR (P4d and later).</td>
      <td>Boolean</td>
      <td>0/1 (Default: 0)</td>
   </tr>
   <tr>
      <td><code>OFI_NCCL_ERRORCHECK_MUTEX</code></td>
      <td>If non-zero, fail if a thread attempts to relock a mutex that it has already
      locked (used for debug).</td>
      <td>Boolean</td>
      <td>Default:</br>1 if debugging is enabled,</br>0 otherwise</td>
   </tr>
   <tr>
      <td><code>OFI_NCCL_EARLY_COMPLETION</code></td>
      <td>If zero, disable receive request early completion.
      If non-zero, receiver side marks request completion immediately after CTRL message send completion and does not wait for RDMA write operation completion By default, it depends on provider's data progress model, if FI_PROGRESS_AUTO, early completion is enabled. Otherwise, disabled </td>
      <td>Integer</td>
      <td>Default: -1</td>
   </tr>
   <tr>
      <td><code>OFI_NCCL_FORCE_NUM_RAILS</code></td>
      <td>Number of rails that the rdma transport should build. If the number of rails is more than the number of NICs, then the number of rails must be a multiple of the number of NICs. If set to 0, the rdma transport will allow heterogenous groupings of network interfaces across devices. </td>
      <td>Integer</td>
      <td>Any non-negative integer. Defaults to 0.
      </td>
   </tr>
   <tr>
      <td><code>OFI_NCCL_CQ_SIZE</code></td>
      <td>Completion queue length requested from Libfabric. Defaults to 12,288 entries based on a historical guess. Needs to be set to at least <code>num_communicators * (OFI_NCCL_RDMA_MAX_POSTED_EAGER_BUFFERS + (NCCL_MAX_REQUESTS * 2)) + OFI_NCCL_RDMA_MAX_POSTED_CONROL_BUFFERS</code> to avoid CQ overflows or receiver not ready errors due to CQ exhaustion.</td>
      <td>Integer</td>
      <td>Default: 12288</td>
   </tr>
   <tr>
      <td><code>OFI_NCCL_SCHED_MAX_SMALL_RR_SIZE</code></td>
      <td>The RDMA transport round robin scheduler has two round robin counts, for small (likely control) and medium (likely data) messages. Small messages are always handled with a single transmission on the current small message round-robin rail. Medium messages are striped across multiple rails if their size is greater than OFI_NCCL_MIN_STRIPE_SIZE, otherwise they are also sent in one transmission on the current medium message round-robin rail. This parameter moves the threshold for the maximum "small" message size. Messages with the exact size as the threshold value are considered medium messages.</td>
      <td>Integer</td>
      <td>Default: 64</td>
   </tr>
   <tr>
      <td><code>OFI_NCCL_RDMA_MIN_POSTED_EAGER_BUFFERS</code></td>
      <td>Minimum eager rx buffers posted per endpoint. The plugin will attempt to post more eager rx buffers if we dip below this threshold, allocating eager new rx buffers if needed.</td>
      <td>Integer</td>
      <td>Default: 64</td>
   </tr>
   <tr>
      <td><code>OFI_NCCL_RDMA_MAX_POSTED_EAGER_BUFFERS</code></td>
      <td>Maximum eager rx buffers posted per endpoint. The plugin will not attempt to post more eager rx buffers if we reach this threshold, returning available eager rx buffers to the free list if needed.</td>
      <td>Integer</td>
      <td>Default: 128</td>
   </tr>
   <tr>
      <td><code>OFI_NCCL_RDMA_MIN_POSTED_CONTROL_BUFFERS</code></td>
      <td>Minimum control rx buffers posted per endpoint. The plugin will attempt to post more control rx buffers if we dip below this threshold, allocating new control rx buffers if needed.</td>
      <td>Integer</td>
      <td>Default: 1920</td>
   </tr>
   <tr>
      <td><code>OFI_NCCL_RDMA_MAX_POSTED_CONTROL_BUFFERS</code></td>
      <td>Maximum control rx buffers posted per endpoint. The plugin will not attempt to post more control rx buffers if we reach this threshold, returning available control rx buffers to the free list if needed.</td>
      <td>Integer</td>
      <td>Default: 2048</td>
   </tr>
   <tr>
      <td><code>OFI_NCCL_RR_CTRL_MSG</code></td>
      <td>Whether to spread control messages across multiple rails in round robin fashion or send it consistently on one rail.</td>
      <td>Boolean</td>
      <td>0/1 (Default: 1)</td>
   </tr>
   <tr>
      <td><code>OFI_NCCL_CM_NUM_RX_BUFFERS</code></td>
      <td>Number of RX buffers to post for the connection manager endpoint (for connection establishment). Posting buffers will use more memory, but may make connection establishment complete more quickly, especially with large numbers of ranks.</td>
      <td>Integer</td>
      <td>Default: 32</td>
   </tr>
   <tr>
      <td><code>OFI_NCCL_DISABLE_CLOSE_MESSAGE</code></td>
      <td>The close message was intended to enable a future optimization to the plugin's eager protocol (not yet implemented) where sender will not wait to receive a control message from receiver before marking a send complete. Instead, sender waits for a close message when the communicator is closed, indicating it is safe to close the communicator resources. During testing of fault-tolerance (NCCL restart after abort), situations were found where the plugin hangs while waiting for a close message, specifically when some ranks enter an abort state (due to having inflight requests) and some don't. Until there is a long-term fix for this, the close message is disabled by default.</td>
      <td>Boolean</td>
      <td>0/1  (Default: 1)</td>
   </tr>
   <tr>
      <td><code>OFI_NCCL_SKIP_NICS_WITHOUT_ACCEL_AT_SAME_PCI_LEVEL </code></td>
      <td>Skip nics that do not have an accelerator at the same pci level. By default it is set to false for all platforms except for GB200 for which it is set to true.</td>
      <td>Boolean</td>
      <td>0/1  (Default: 0)</td>
   </tr>
   <tr>
      <td><code>OFI_NCCL_PCI_RELAXED_ORDERING</code></td>
      <td>Controls PCIe relaxed ordering on EFA data memory registrations. When enabled, the plugin requests <code>FI_EFA_MR_RELAXED_ORDERING</code> on send, receive, and internal buffers, which can improve inbound-write throughput. The flag takes effect only with the EFA provider and a libfabric that supports <code>FI_EFA_MR_RELAXED_ORDERING</code>.</td>
      <td>Boolean</td>
      <td>0/1  (Default: 1)</td>
   </tr>
</table>

Note: Similar to NCCL or Libfabric, the plugin dynamically loads CUDA dependencies at runtime, specifically `libcuda.so`.  Like NCCL and
Libfabric, the plugin does not find CUDA libraries with the `CUDA_HOME` environment variable.  `dlopen()` will use the `LD_LIBRARY_PATH` environment variable and then your system's default search path to find `libcuda.so`.  We do this to match NCCL and Libfabric behaviors so that all three components find the same CUDA installation.

### Deprecated OFI NCCL plugin Runtime Configurations
<table>
   <thead>
      <th>Parameter</th>
      <th>Description</th>
      <th>Deprecated Since</th>
      <th>Removed Since</th>
      <th>Type</th>
      <th>Accepted Value</th>
   </thead>
   <tr>
      <td><code>OFI_NCCL_RDMA_MIN_POSTED_BOUNCE_BUFFERS</code></td>
      <td>Deprecated value for the minimum number of rx buffers posted to be used by both eager and control messages. Please use <code>OFI_NCCL_RDMA_MIN_POSTED_CONTROL_BUFFERS</code> or <code>OFI_NCCL_RDMA_MIN_POSTED_EAGER_BUFFERS</code>. RDMA transport plugin initialization will fail if set.</td>
      <td>1.15.0</td>
      <td>1.19.0</td>
      <td>Integer</td>
      <td>Default: -1 (unset default)</td>
   </tr>
   <tr>
      <td><code>OFI_NCCL_RDMA_MAX_POSTED_BOUNCE_BUFFERS</code></td>
      <td>Deprecated value for the maximum number of rx buffers posted to be used by both eager and control messages. Please use <code>OFI_NCCL_RDMA_MAX_POSTED_CONTROL_BUFFERS</code> or <code>OFI_NCCL_RDMA_MAX_POSTED_EAGER_BUFFERS</code>. RDMA transport plugin initialization will fail if set.</td>
      <td>1.15.0</td>
      <td>1.19.0</td>
      <td>Integer</td>
      <td>Default: -1 (unset default)</td>
   </tr>
   <tr>
      <td><code>OFI_NCCL_ENDPOINT_PER_COMM</code></td>
      <td>Endpoint per comm support has been removed. This option is ignored if set.</td>
      <td>1.19.0</td>
      <td></td>
      <td>Boolean</td>
      <td>0/1 (Default: 0)</td>
   </tr>
</table>

## Libfabric Runtime Configurations for EFA

<table>
   <thead>
      <th>Parameter</th>
      <th>Description</th>
   </thead>
   <tr>
      <td><code>FI_EFA_USE_HUGE_PAGE=0</code></td>
      <td>Set to 0 when Python's <code>os.fork()</code> causes <code>OSError:
      Cannot allocate memory</code> errors.  Typically caused by multi-process
      PyTorch data loaders. Disabling huge page causes minor performance hit,
      but it's needed to prevent fork fails due to the operating system running
      out of hugepages.</td>
   </tr>
   <tr>
      <td><code>FI_EFA_FORK_SAFE=1</code></td>
      <td>Requests Libfabric to enable
      fork-safe support in legacy versions of the rdma-core library.  Libfabric checks
      if additional handling is required for fork safety, and does not introduce this
      additional overhead of setting <code>MADV_DONTFORK</code> for new versions of rdma-core (38.0
      and later) and the Linux kernel that support copy-on-fork for pinned memory
      (5.13 and later). These new versions are always fork-safe and additional
      support in userspace is not required. When legacy versions of the kernel and
      rdma-core are used, setting FI_EFA_FORK_SAFE to 1 disables the use of huge pages
      in Libfabric.  To prevent data corruption, the EFA provider registers an atfork
      handler which will abort the process whenever it believes rdma-core is not
      fork-safe.  NCCL applications heavily re-use the buffers for communication and
      thus are not sensitive to increased memory registration costs. To prevent NCCL
      based applications from getting aborted when using fork(), plugin versions
      newer than v1.6 explicitly enables FI_EFA_FORK_SAFE,
      even in legacy environments where the overhead is high. Users running a
      version older than that might want to set it to 1 in their environment</td>
   </tr>
</table>

Various aspects of the plugin can be configured using the following variables at run-time.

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
      <td>Protocol to use for implementing send/recv operations.
      Default is `SENDRECV`, which uses the Libfabric tagged send/recv
      interface.  This implementation will give the best performance
      on hardware that implements tagged sends natively, and likely
      most Libfabric implementations that include an eager send
      optimization for GPU buffers.  The other valid option is `RDMA`,
      which implements a sender-managed receive queue using RDMA write
      operations and supports multi-rail channels per GPU.  The `RDMA`
      protocol is likely to work better than `SENDRECV` on networks that
      do not have an eager optimization or that have multiple NICs per
      GPU.</td>
      <td>String</td>
      <td>Default: SENDRECV</td>
   </tr>
   <tr>
      <td><code>OFI_NCCL_TOPO_FILE_WRITE_ENABLE</code></td>
      <td> When enabled and RDMA communication protocol is used, write
      NCCL topology file and set environment variable
      `NCCL_TOPO_FILE`. By default, plugin writes the NCCL topology
      file to a unique temporary file using file path template
      `/tmp/aws-ofi-nccl-topo-XXXXXX` and the file is deleted at
      normal process termination. See environment variable
      `OFI_NCCL_TOPO_FILE_TEMPLATE` to control the file
      destination.</td>
      <td>Boolean</td>
      <td>0/1 (Default: 0)</td>
   </tr>
   <tr>
      <td><code>OFI_NCCL_TOPO_FILE_TEMPLATE</code></td>
      <td>Template path to a file to control the location where NCCL
      topology is written to. In case plugin writes a NCCL topology
      file and `OFI_NCCL_TOPO_FILE_TEMPLATE` is set, plugin creates a
      unique file using the provided template and writes topology to
      that file. The last six characters of the template must be
      `XXXXXX` and will be replaced to make the filename unique. Note
      that the unique topology file will not be deleted at process
      termination in this case.</td>
      <td>String</td>
      <td>Default: Unset</td>
   </tr>
   <tr>
      <td><code>OFI_NCCL_ROUND_ROBIN_THRESHOLD</code></td>
      <td>Adjust the maximum size of `RDMA` protocol messages that are
      assigned to multi-rail channels in round-robin mode. Messages larger
      than the threshold are multiplexed over all channels to increase
      network throughput. In general, users should not have to adjust this
      value. A very small threshold may cause the `RDMA` protocol
      initialization fail since RDMA protocol control messages
      shall not be multiplexed.</td>
      <td>Integer</td>
      <td>Default: 256KiB</td>
   </tr>
   <tr>
      <td><code>OFI_NCCL_NET_LATENCY</code></td>
      <td>Internode network latency in us reported to NCCL.</td>
      <td>Integer</td>
      <td>Any non-negative integer. Defaults to 0, unless the configured
      platform sets a specific value.
      </td>
   </tr>
   <tr>
      <td><code>OFI_NCCL_EAGER_MAX_SIZE</code></td>
      <td>Eager message size limit when using RDMA protocol. Message sizes greater than
      this limit will always be sent using RDMA write instead of eagerly.</td>
      <td>Integer</td>
      <td>Any non-negative integer, though must be <= ROUND_ROBIN_THRESHOLD. Defaults to 8KiB.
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
      <td><code>MR_KEY_SIZE</code></td>
      <td>Specify the memory registration key size in bytes when using a libfabric provider
      that supports application-selected memory registration keys.</td>
      <td>Integer</td>
      <td>Default: 2</td>
   </tr>
   <tr>
      <td><code>MR_CACHE_DISABLE</code></td>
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
      <td><code>DOMAIN_PER_THREAD</code></td>
      <td>By default, the plugin creates one Libfabric domain per process. On AWS Tranium
      instances, it creates one domain per thread instead. This variable can override the
      default behavior.</td>
      <td>Integer</td>
      <td>default:</br>-1 (unset default): use the platform-specific configuration.
      </br>0: Allocate one domain per process</br>1: Allocate one domain per thread
</td>
   </tr>
   <tr>
      <td><code>DISABLE_NATIVE_RDMA_CHECK</code></td>
      <td>On AWS platforms the plugin checks for native RDMA write support when using the
      RDMA protocol. This variable can disable this check to allow using the RDMA protocol
      even on platforms where native RDMA write is not supported (or cannot be verified
      to be supported).</td>
      <td>Boolean</td>
      <td>0/1 (Default: 0)</td>
   </tr>
   <tr>
      <td><code>DISABLE_GDR_REQUIRED_CHECK</code></td>
      <td>Disable the check for required GDR support on AWS instances. When this check is
      disabled, the plugin can be used without GDR support even on platforms that support
      GDR (P4d and later).</td>
      <td>Boolean</td>
      <td>0/1 (Default: 0)</td>
   </tr>
   <tr>
      <td><code>RDMA_MIN_POSTED_BOUNCE_BUFFERS</code></td>
      <td>Minimum bounce buffers posted per endpoint. The plugin will attempt to post more
      bounce buffers if we dip below this threshold, allocating new bounce buffers if
      needed.</td>
      <td>Integer</td>
      <td>Default: 64</td>
   </tr>
   <tr>
      <td><code>RDMA_MAX_POSTED_BOUNCE_BUFFERS</code></td>
      <td>Maximum bounce buffers posted per endpoint. The plugin will not attempt to post
      more bounce buffers if it reaches this threshold.</td>
      <td>Integer</td>
      <td>Default: 128</td>
   </tr>
   <tr>
      <td><code>ERRORCHECK_MUTEX</code></td>
      <td>If non-zero, fail if a thread attempts to relock a mutex that it has already
      locked (used for debug).</td>
      <td>Boolean</td>
      <td>Default:</br>1 if debugging is enabled,</br>0 otherwise</td>
   </tr>
   <tr>
      <td><code>ENDPOINT_PER_COMM</code></td>
      <td>If zero, create a Libfabric endpoint per domain, shared across all communicators.
      If non-zero, create different endpoints for receive communicators connected to the
      same source endpoint, while using a shared completion queue.</td>
      <td>Boolean</td>
      <td>0/1 (Default: 0)</td>
   </tr>
</table>


Note: Similar to NCCL or Libfabric, the plugin dynamically loads CUDA dependencies at runtime, specifically `libcuda.so`.  Like NCCL and
Libfabric, the plugin does not find CUDA libraries with the `CUDA_HOME` environment variable.  `dlopen()` will use the `LD_LIBRARY_PATH` environment variable and then your system's default search path to find `libcuda.so`.  We do this to match NCCL and Libfabric behaviors so that all three components find the same CUDA installation.
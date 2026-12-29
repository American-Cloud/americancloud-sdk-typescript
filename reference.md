# Reference
## vms
<details><summary><code>client.vms.<a href="/src/api/resources/vms/client/Client.ts">listVms</a>({ ...params }) -> AmericancloudApi.ListVmsResponse</code></summary>
<dl>
<dd>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.vms.listVms();

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `AmericancloudApi.ListVmsRequest` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `VmsClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.vms.<a href="/src/api/resources/vms/client/Client.ts">createVms</a>({ ...params }) -> AmericancloudApi.CreateVmResponseDto</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Creates a new VM and returns it. To preview pricing without creating anything, use `POST /compute/vms/cost-estimate` instead.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.vms.createVms({
    name: "my-new-vm",
    region: "us-west-0",
    vmPackage: "standard-custom",
    vmSpecs: {
        vcpu: 2,
        memoryMb: 2048,
        rootDiskGb: 50
    },
    image: "ubuntu-22.04",
    subscriptionPeriod: "hourly"
});

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `AmericancloudApi.CreateVmDto` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `VmsClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.vms.<a href="/src/api/resources/vms/client/Client.ts">getMetricsVms</a>({ ...params }) -> AmericancloudApi.VmMetricSampleDto[]</code></summary>
<dl>
<dd>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.vms.getMetricsVms({
    id: "123e4567-e89b-12d3-a456-426614174000",
    hours: 24,
    sample_period: 10
});

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `AmericancloudApi.GetMetricsVmsRequest` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `VmsClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.vms.<a href="/src/api/resources/vms/client/Client.ts">resetPasswordVms</a>({ ...params }) -> AmericancloudApi.VmPasswordResetResponseDto</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Resets the VM password. You can optionally provide a custom password, or let the system generate one. The VM must be stopped for this operation. IMPORTANT: The password is only returned once - save it immediately.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.vms.resetPasswordVms({
    id: "123e4567-e89b-12d3-a456-426614174000"
});

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `AmericancloudApi.ResetPasswordDto` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `VmsClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.vms.<a href="/src/api/resources/vms/client/Client.ts">getVms</a>({ ...params }) -> AmericancloudApi.VmResponseDto</code></summary>
<dl>
<dd>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.vms.getVms({
    id: "123e4567-e89b-12d3-a456-426614174000"
});

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `AmericancloudApi.GetVmsRequest` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `VmsClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.vms.<a href="/src/api/resources/vms/client/Client.ts">deleteVms</a>({ ...params }) -> void</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Deletes the virtual machine. If its network was auto-created and no other VMs remain on it, that network is also deleted and its public IPs released; networks you created explicitly are left untouched. Delete any snapshots of the root disk before you delete the virtual machine.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.vms.deleteVms({
    id: "123e4567-e89b-12d3-a456-426614174000"
});

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `AmericancloudApi.DeleteVmsRequest` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `VmsClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.vms.<a href="/src/api/resources/vms/client/Client.ts">getCostEstimateVms</a>({ ...params }) -> AmericancloudApi.CostEstimateResponseDto</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Returns the estimated cost for a VM with the given specs without creating it. Accepts the same body as create.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.vms.getCostEstimateVms({
    name: "my-new-vm",
    region: "us-west-0",
    vmPackage: "standard-custom",
    vmSpecs: {
        vcpu: 2,
        memoryMb: 2048,
        rootDiskGb: 50
    },
    image: "ubuntu-22.04",
    subscriptionPeriod: "hourly"
});

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `AmericancloudApi.CreateVmDto` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `VmsClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.vms.<a href="/src/api/resources/vms/client/Client.ts">powerVms</a>({ ...params }) -> AmericancloudApi.VmPowerActionResponseDto</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Start, stop, or reboot a virtual machine
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.vms.powerVms({
    id: "123e4567-e89b-12d3-a456-426614174000",
    action: "start",
    force: false
});

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `AmericancloudApi.PowerVmsRequest` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `VmsClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.vms.<a href="/src/api/resources/vms/client/Client.ts">scaleVms</a>({ ...params }) -> void</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Scale a virtual machine to new CPU and/or memory specifications. When the VM is stopped, both scale-up and scale-down are allowed. When running, only scale-up is permitted.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.vms.scaleVms({
    id: "123e4567-e89b-12d3-a456-426614174000"
});

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `AmericancloudApi.ScaleVmDto` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `VmsClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.vms.<a href="/src/api/resources/vms/client/Client.ts">resizeDiskVms</a>({ ...params }) -> AmericancloudApi.VmDiskResizeResponseDto</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Resizes the root disk of a virtual machine. The new size must be larger than the current root disk size.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.vms.resizeDiskVms({
    id: "123e4567-e89b-12d3-a456-426614174000",
    sizeGb: 200
});

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `AmericancloudApi.ResizeVmDiskDto` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `VmsClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.vms.<a href="/src/api/resources/vms/client/Client.ts">createConsoleVms</a>({ ...params }) -> AmericancloudApi.VmConsoleResponseDto</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Creates a console endpoint URL for accessing the VM console. Returns the console URL and optional websocket URL.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.vms.createConsoleVms({
    id: "123e4567-e89b-12d3-a456-426614174000"
});

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `AmericancloudApi.CreateConsoleVmsRequest` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `VmsClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.vms.<a href="/src/api/resources/vms/client/Client.ts">updateHostnameVms</a>({ ...params }) -> AmericancloudApi.VmHostnameUpdateResponseDto</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Updates the hostname of a virtual machine. The new value also becomes the `name` of the VM in `GET /compute/vms/{id}` and `GET /compute/vms`, after a short time. The operating system of the VM uses the new hostname only after the VM is stopped and started, and `message` in the answer repeats this.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.vms.updateHostnameVms({
    id: "123e4567-e89b-12d3-a456-426614174000",
    hostname: "my-web-server"
});

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `AmericancloudApi.UpdateHostnameVmsRequest` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `VmsClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.vms.<a href="/src/api/resources/vms/client/Client.ts">reinstallVms</a>({ ...params }) -> AmericancloudApi.VmReinstallResponseDto</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Reinstalls a virtual machine from its current template or a new template. This will erase all data on the root disk.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.vms.reinstallVms({
    id: "123e4567-e89b-12d3-a456-426614174000",
    image: "ubuntu-22.04"
});

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `AmericancloudApi.ReinstallVmsRequest` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `VmsClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

## vm-packages
<details><summary><code>client.vmPackages.<a href="/src/api/resources/vmPackages/client/Client.ts">listVmPackages</a>({ ...params }) -> AmericancloudApi.ListVmPackagesResponse</code></summary>
<dl>
<dd>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.vmPackages.listVmPackages();

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `AmericancloudApi.ListVmPackagesRequest` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `VmPackagesClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.vmPackages.<a href="/src/api/resources/vmPackages/client/Client.ts">getVmPackages</a>({ ...params }) -> AmericancloudApi.VmPackageDto</code></summary>
<dl>
<dd>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.vmPackages.getVmPackages({
    id: "123e4567-e89b-12d3-a456-426614174000"
});

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `AmericancloudApi.GetVmPackagesRequest` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `VmPackagesClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.vmPackages.<a href="/src/api/resources/vmPackages/client/Client.ts">getByLabelVmPackages</a>({ ...params }) -> AmericancloudApi.VmPackageDto</code></summary>
<dl>
<dd>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.vmPackages.getByLabelVmPackages({
    label: "standard-2-4"
});

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `AmericancloudApi.GetByLabelVmPackagesRequest` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `VmPackagesClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

## regions
<details><summary><code>client.regions.<a href="/src/api/resources/regions/client/Client.ts">listRegions</a>({ ...params }) -> AmericancloudApi.ListRegionsResponse</code></summary>
<dl>
<dd>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.regions.listRegions();

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `AmericancloudApi.ListRegionsRequest` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `RegionsClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.regions.<a href="/src/api/resources/regions/client/Client.ts">getRegions</a>({ ...params }) -> AmericancloudApi.RegionDto</code></summary>
<dl>
<dd>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.regions.getRegions({
    id: "123e4567-e89b-12d3-a456-426614174000"
});

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `AmericancloudApi.GetRegionsRequest` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `RegionsClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.regions.<a href="/src/api/resources/regions/client/Client.ts">getByLabelRegions</a>({ ...params }) -> AmericancloudApi.RegionDto</code></summary>
<dl>
<dd>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.regions.getByLabelRegions({
    label: "sjc0"
});

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `AmericancloudApi.GetByLabelRegionsRequest` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `RegionsClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

## images
<details><summary><code>client.images.<a href="/src/api/resources/images/client/Client.ts">listImages</a>({ ...params }) -> AmericancloudApi.ListImagesResponse</code></summary>
<dl>
<dd>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.images.listImages();

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `AmericancloudApi.ListImagesRequest` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `ImagesClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.images.<a href="/src/api/resources/images/client/Client.ts">getImages</a>({ ...params }) -> AmericancloudApi.ImageDto</code></summary>
<dl>
<dd>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.images.getImages({
    id: "123e4567-e89b-12d3-a456-426614174000"
});

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `AmericancloudApi.GetImagesRequest` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `ImagesClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.images.<a href="/src/api/resources/images/client/Client.ts">getByLabelImages</a>({ ...params }) -> AmericancloudApi.ImageDto</code></summary>
<dl>
<dd>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.images.getByLabelImages({
    label: "ubuntu-22.04"
});

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `AmericancloudApi.GetByLabelImagesRequest` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `ImagesClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

## isolated-networks
<details><summary><code>client.isolatedNetworks.<a href="/src/api/resources/isolatedNetworks/client/Client.ts">listIsolatedNetworks</a>({ ...params }) -> AmericancloudApi.ListIsolatedNetworksResponse</code></summary>
<dl>
<dd>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.isolatedNetworks.listIsolatedNetworks();

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `AmericancloudApi.ListIsolatedNetworksRequest` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `IsolatedNetworksClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.isolatedNetworks.<a href="/src/api/resources/isolatedNetworks/client/Client.ts">createIsolatedNetworks</a>({ ...params }) -> AmericancloudApi.IsolatedNetworkResponseDto</code></summary>
<dl>
<dd>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.isolatedNetworks.createIsolatedNetworks({
    name: "production-network",
    region: "sjc0"
});

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `AmericancloudApi.CreateIsolatedNetworkDto` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `IsolatedNetworksClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.isolatedNetworks.<a href="/src/api/resources/isolatedNetworks/client/Client.ts">getIsolatedNetworks</a>({ ...params }) -> AmericancloudApi.DetailedIsolatedNetworkResponseDto</code></summary>
<dl>
<dd>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.isolatedNetworks.getIsolatedNetworks({
    id: "123e4567-e89b-12d3-a456-426614174000"
});

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `AmericancloudApi.GetIsolatedNetworksRequest` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `IsolatedNetworksClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.isolatedNetworks.<a href="/src/api/resources/isolatedNetworks/client/Client.ts">updateIsolatedNetworks</a>({ ...params }) -> AmericancloudApi.IsolatedNetworkResponseDto</code></summary>
<dl>
<dd>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.isolatedNetworks.updateIsolatedNetworks({
    id: "123e4567-e89b-12d3-a456-426614174000"
});

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `AmericancloudApi.UpdateIsolatedNetworkDto` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `IsolatedNetworksClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.isolatedNetworks.<a href="/src/api/resources/isolatedNetworks/client/Client.ts">deleteIsolatedNetworks</a>({ ...params }) -> void</code></summary>
<dl>
<dd>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.isolatedNetworks.deleteIsolatedNetworks({
    id: "123e4567-e89b-12d3-a456-426614174000"
});

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `AmericancloudApi.DeleteIsolatedNetworksRequest` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `IsolatedNetworksClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.isolatedNetworks.<a href="/src/api/resources/isolatedNetworks/client/Client.ts">restartIsolatedNetworks</a>({ ...params }) -> void</code></summary>
<dl>
<dd>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.isolatedNetworks.restartIsolatedNetworks({
    id: "123e4567-e89b-12d3-a456-426614174000"
});

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `AmericancloudApi.RestartIsolatedNetworksRequest` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `IsolatedNetworksClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

## vpc-networks
<details><summary><code>client.vpcNetworks.<a href="/src/api/resources/vpcNetworks/client/Client.ts">listVpcNetworks</a>({ ...params }) -> AmericancloudApi.ListVpcNetworksResponse</code></summary>
<dl>
<dd>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.vpcNetworks.listVpcNetworks();

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `AmericancloudApi.ListVpcNetworksRequest` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `VpcNetworksClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.vpcNetworks.<a href="/src/api/resources/vpcNetworks/client/Client.ts">createVpcNetworks</a>({ ...params }) -> AmericancloudApi.DetailedVpcNetworkResponseDto</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Creates a new VPC. To preview pricing without creating anything, use POST /networks/vpc/cost-estimate.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.vpcNetworks.createVpcNetworks({
    name: "production-vpc",
    region: "sjc0",
    cidr: "10.0.0.0/16"
});

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `AmericancloudApi.CreateVpcNetworkDto` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `VpcNetworksClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.vpcNetworks.<a href="/src/api/resources/vpcNetworks/client/Client.ts">getVpcNetworks</a>({ ...params }) -> AmericancloudApi.DetailedVpcNetworkResponseDto</code></summary>
<dl>
<dd>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.vpcNetworks.getVpcNetworks({
    id: "123e4567-e89b-12d3-a456-426614174000"
});

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `AmericancloudApi.GetVpcNetworksRequest` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `VpcNetworksClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.vpcNetworks.<a href="/src/api/resources/vpcNetworks/client/Client.ts">updateVpcNetworks</a>({ ...params }) -> AmericancloudApi.VpcNetworkResponseDto</code></summary>
<dl>
<dd>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.vpcNetworks.updateVpcNetworks({
    id: "123e4567-e89b-12d3-a456-426614174000"
});

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `AmericancloudApi.UpdateVpcNetworkDto` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `VpcNetworksClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.vpcNetworks.<a href="/src/api/resources/vpcNetworks/client/Client.ts">deleteVpcNetworks</a>({ ...params }) -> void</code></summary>
<dl>
<dd>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.vpcNetworks.deleteVpcNetworks({
    id: "123e4567-e89b-12d3-a456-426614174000"
});

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `AmericancloudApi.DeleteVpcNetworksRequest` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `VpcNetworksClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.vpcNetworks.<a href="/src/api/resources/vpcNetworks/client/Client.ts">getCostEstimateVpcNetworks</a>({ ...params }) -> AmericancloudApi.CostEstimateResponseDto</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Returns the estimated cost for a VPC with the given configuration without creating it. Accepts the same body as create.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.vpcNetworks.getCostEstimateVpcNetworks({
    name: "production-vpc",
    region: "sjc0",
    cidr: "10.0.0.0/16"
});

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `AmericancloudApi.CreateVpcNetworkDto` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `VpcNetworksClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.vpcNetworks.<a href="/src/api/resources/vpcNetworks/client/Client.ts">createTierVpcNetworks</a>({ ...params }) -> AmericancloudApi.VpcTierResponseDto</code></summary>
<dl>
<dd>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.vpcNetworks.createTierVpcNetworks({
    name: "web-tier",
    vpcId: "123e4567-e89b-12d3-a456-426614174000",
    gateway: "10.0.0.1",
    netmask: "255.255.255.0"
});

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `AmericancloudApi.CreateVpcTierDto` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `VpcNetworksClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.vpcNetworks.<a href="/src/api/resources/vpcNetworks/client/Client.ts">getTierVpcNetworks</a>({ ...params }) -> AmericancloudApi.VpcTierDetailResponseDto</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Returns a single network tier of a VPC.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.vpcNetworks.getTierVpcNetworks({
    id: "123e4567-e89b-12d3-a456-426614174000",
    tierId: "123e4567-e89b-12d3-a456-426614174000"
});

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `AmericancloudApi.GetTierVpcNetworksRequest` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `VpcNetworksClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.vpcNetworks.<a href="/src/api/resources/vpcNetworks/client/Client.ts">updateTierVpcNetworks</a>({ ...params }) -> AmericancloudApi.VpcTierDetailResponseDto</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Updates the name and/or description of a network tier.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.vpcNetworks.updateTierVpcNetworks({
    id: "123e4567-e89b-12d3-a456-426614174000",
    tierId: "123e4567-e89b-12d3-a456-426614174000"
});

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `AmericancloudApi.UpdateVpcTierDto` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `VpcNetworksClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.vpcNetworks.<a href="/src/api/resources/vpcNetworks/client/Client.ts">deleteTierVpcNetworks</a>({ ...params }) -> void</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Deletes a single network tier from a VPC, leaving the rest of the VPC intact.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.vpcNetworks.deleteTierVpcNetworks({
    id: "123e4567-e89b-12d3-a456-426614174000",
    tierId: "123e4567-e89b-12d3-a456-426614174000"
});

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `AmericancloudApi.DeleteTierVpcNetworksRequest` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `VpcNetworksClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.vpcNetworks.<a href="/src/api/resources/vpcNetworks/client/Client.ts">restartTierVpcNetworks</a>({ ...params }) -> void</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Restarts a single network tier of a VPC.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.vpcNetworks.restartTierVpcNetworks({
    id: "123e4567-e89b-12d3-a456-426614174000",
    tierId: "123e4567-e89b-12d3-a456-426614174000"
});

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `AmericancloudApi.RestartTierVpcNetworksRequest` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `VpcNetworksClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.vpcNetworks.<a href="/src/api/resources/vpcNetworks/client/Client.ts">restartVpcNetworks</a>({ ...params }) -> void</code></summary>
<dl>
<dd>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.vpcNetworks.restartVpcNetworks({
    id: "123e4567-e89b-12d3-a456-426614174000"
});

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `AmericancloudApi.RestartVpcNetworksRequest` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `VpcNetworksClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

## public-ips
<details><summary><code>client.publicIps.<a href="/src/api/resources/publicIps/client/Client.ts">listPublicIps</a>({ ...params }) -> AmericancloudApi.ListPublicIpsResponse</code></summary>
<dl>
<dd>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.publicIps.listPublicIps();

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `AmericancloudApi.ListPublicIpsRequest` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `PublicIpsClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.publicIps.<a href="/src/api/resources/publicIps/client/Client.ts">reservePublicIps</a>({ ...params }) -> AmericancloudApi.PublicIpResponseDto</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Reserves a public IP address and associates it with the specified virtual machine. The region is automatically inferred from the virtual machine. To preview pricing without reserving anything, use POST /networks/public-ip/cost-estimate.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.publicIps.reservePublicIps({
    region: "us-west-0"
});

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `AmericancloudApi.ReservePublicIpDto` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `PublicIpsClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.publicIps.<a href="/src/api/resources/publicIps/client/Client.ts">listByIsolatedNetworkPublicIps</a>({ ...params }) -> AmericancloudApi.ListByIsolatedNetworkPublicIpsResponse</code></summary>
<dl>
<dd>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.publicIps.listByIsolatedNetworkPublicIps({
    isolatedNetworkId: "123e4567-e89b-12d3-a456-426614174000"
});

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `AmericancloudApi.ListByIsolatedNetworkPublicIpsRequest` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `PublicIpsClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.publicIps.<a href="/src/api/resources/publicIps/client/Client.ts">listByVpcPublicIps</a>({ ...params }) -> AmericancloudApi.ListByVpcPublicIpsResponse</code></summary>
<dl>
<dd>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.publicIps.listByVpcPublicIps({
    vpcId: "123e4567-e89b-12d3-a456-426614174000"
});

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `AmericancloudApi.ListByVpcPublicIpsRequest` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `PublicIpsClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.publicIps.<a href="/src/api/resources/publicIps/client/Client.ts">getPublicIps</a>({ ...params }) -> AmericancloudApi.PublicIpResponseDto</code></summary>
<dl>
<dd>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.publicIps.getPublicIps({
    id: "123e4567-e89b-12d3-a456-426614174000"
});

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `AmericancloudApi.GetPublicIpsRequest` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `PublicIpsClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.publicIps.<a href="/src/api/resources/publicIps/client/Client.ts">releasePublicIps</a>({ ...params }) -> void</code></summary>
<dl>
<dd>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.publicIps.releasePublicIps({
    id: "123e4567-e89b-12d3-a456-426614174000"
});

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `AmericancloudApi.ReleasePublicIpsRequest` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `PublicIpsClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.publicIps.<a href="/src/api/resources/publicIps/client/Client.ts">getCostEstimatePublicIps</a>() -> AmericancloudApi.CostEstimateResponseDto</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Returns the estimated cost of reserving a public IP address without reserving one.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.publicIps.getCostEstimatePublicIps();

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**requestOptions:** `PublicIpsClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.publicIps.<a href="/src/api/resources/publicIps/client/Client.ts">changeSourceNatIpPublicIps</a>({ ...params }) -> void</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Changes the source NAT IP for the specified public IP address
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.publicIps.changeSourceNatIpPublicIps({
    id: "123e4567-e89b-12d3-a456-426614174000",
    networkId: "123e4567-e89b-12d3-a456-426614174000"
});

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `AmericancloudApi.ChangeSourceNatIpDto` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `PublicIpsClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.publicIps.<a href="/src/api/resources/publicIps/client/Client.ts">enableStaticNatPublicIps</a>({ ...params }) -> void</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Enables static NAT for the specified public IP by associating it with a virtual machine. A public IP of a VPC takes the VPC tier of that virtual machine.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.publicIps.enableStaticNatPublicIps({
    id: "123e4567-e89b-12d3-a456-426614174000",
    virtualMachineId: "123e4567-e89b-12d3-a456-426614174000"
});

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `AmericancloudApi.EnableStaticNatDto` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `PublicIpsClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.publicIps.<a href="/src/api/resources/publicIps/client/Client.ts">disableStaticNatPublicIps</a>({ ...params }) -> void</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Disables static NAT for the specified public IP address
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.publicIps.disableStaticNatPublicIps({
    id: "123e4567-e89b-12d3-a456-426614174000"
});

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `AmericancloudApi.DisableStaticNatPublicIpsRequest` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `PublicIpsClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

## firewall-rules
<details><summary><code>client.firewallRules.<a href="/src/api/resources/firewallRules/client/Client.ts">listFirewallRules</a>({ ...params }) -> AmericancloudApi.ListFirewallRulesResponse</code></summary>
<dl>
<dd>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.firewallRules.listFirewallRules({
    ipId: "123e4567-e89b-12d3-a456-426614174000"
});

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `AmericancloudApi.ListFirewallRulesRequest` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `FirewallRulesClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.firewallRules.<a href="/src/api/resources/firewallRules/client/Client.ts">createFirewallRules</a>({ ...params }) -> AmericancloudApi.FirewallRuleResponseDto</code></summary>
<dl>
<dd>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.firewallRules.createFirewallRules({
    ipId: "123e4567-e89b-12d3-a456-426614174000",
    protocol: "TCP",
    sourceCidrList: "10.0.0.0/24"
});

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `AmericancloudApi.CreateFirewallRuleDto` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `FirewallRulesClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.firewallRules.<a href="/src/api/resources/firewallRules/client/Client.ts">deleteFirewallRules</a>({ ...params }) -> void</code></summary>
<dl>
<dd>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.firewallRules.deleteFirewallRules({
    ruleId: "123e4567-e89b-12d3-a456-426614174000"
});

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `AmericancloudApi.DeleteFirewallRulesRequest` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `FirewallRulesClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

## port-forwarding
<details><summary><code>client.portForwarding.<a href="/src/api/resources/portForwarding/client/Client.ts">listPortForwarding</a>({ ...params }) -> AmericancloudApi.ListPortForwardingResponse</code></summary>
<dl>
<dd>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.portForwarding.listPortForwarding({
    ipId: "123e4567-e89b-12d3-a456-426614174000"
});

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `AmericancloudApi.ListPortForwardingRequest` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `PortForwardingClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.portForwarding.<a href="/src/api/resources/portForwarding/client/Client.ts">createPortForwarding</a>({ ...params }) -> AmericancloudApi.PortForwardingRuleResponseDto</code></summary>
<dl>
<dd>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.portForwarding.createPortForwarding({
    ipId: "123e4567-e89b-12d3-a456-426614174000",
    privatePort: "80",
    publicPort: "8080",
    protocol: "TCP",
    vmId: "123e4567-e89b-12d3-a456-426614174000"
});

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `AmericancloudApi.CreatePortForwardingRuleDto` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `PortForwardingClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.portForwarding.<a href="/src/api/resources/portForwarding/client/Client.ts">deletePortForwarding</a>({ ...params }) -> void</code></summary>
<dl>
<dd>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.portForwarding.deletePortForwarding({
    ruleId: "123e4567-e89b-12d3-a456-426614174000"
});

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `AmericancloudApi.DeletePortForwardingRequest` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `PortForwardingClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

## load-balancer-rules
<details><summary><code>client.loadBalancerRules.<a href="/src/api/resources/loadBalancerRules/client/Client.ts">listLoadBalancerRules</a>({ ...params }) -> AmericancloudApi.ListLoadBalancerRulesResponse</code></summary>
<dl>
<dd>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.loadBalancerRules.listLoadBalancerRules({
    ipId: "123e4567-e89b-12d3-a456-426614174000"
});

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `AmericancloudApi.ListLoadBalancerRulesRequest` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `LoadBalancerRulesClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.loadBalancerRules.<a href="/src/api/resources/loadBalancerRules/client/Client.ts">createLoadBalancerRules</a>({ ...params }) -> AmericancloudApi.LoadBalancerRuleResponseDto</code></summary>
<dl>
<dd>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.loadBalancerRules.createLoadBalancerRules({
    ipId: "123e4567-e89b-12d3-a456-426614174000",
    name: "web-lb",
    algorithm: "roundrobin",
    publicPort: "80",
    privatePort: "8080"
});

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `AmericancloudApi.CreateLoadBalancerRuleDto` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `LoadBalancerRulesClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.loadBalancerRules.<a href="/src/api/resources/loadBalancerRules/client/Client.ts">updateLoadBalancerRules</a>({ ...params }) -> AmericancloudApi.LoadBalancerRuleResponseDto</code></summary>
<dl>
<dd>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.loadBalancerRules.updateLoadBalancerRules({
    ruleId: "123e4567-e89b-12d3-a456-426614174000"
});

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `AmericancloudApi.UpdateLoadBalancerRuleDto` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `LoadBalancerRulesClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.loadBalancerRules.<a href="/src/api/resources/loadBalancerRules/client/Client.ts">deleteLoadBalancerRules</a>({ ...params }) -> void</code></summary>
<dl>
<dd>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.loadBalancerRules.deleteLoadBalancerRules({
    ruleId: "123e4567-e89b-12d3-a456-426614174000"
});

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `AmericancloudApi.DeleteLoadBalancerRulesRequest` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `LoadBalancerRulesClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.loadBalancerRules.<a href="/src/api/resources/loadBalancerRules/client/Client.ts">listInstancesLoadBalancerRules</a>({ ...params }) -> AmericancloudApi.ListInstancesLoadBalancerRulesResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Returns assigned VMs by default. Set applied=false to list VMs available for assignment.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.loadBalancerRules.listInstancesLoadBalancerRules({
    ruleId: "123e4567-e89b-12d3-a456-426614174000"
});

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `AmericancloudApi.ListInstancesLoadBalancerRulesRequest` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `LoadBalancerRulesClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.loadBalancerRules.<a href="/src/api/resources/loadBalancerRules/client/Client.ts">assignVmsLoadBalancerRules</a>({ ...params }) -> void</code></summary>
<dl>
<dd>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.loadBalancerRules.assignVmsLoadBalancerRules({
    ruleId: "123e4567-e89b-12d3-a456-426614174000",
    body: {
        vmIds: ["123e4567-e89b-12d3-a456-426614174000"]
    }
});

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `AmericancloudApi.AssignVmsLoadBalancerRulesRequest` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `LoadBalancerRulesClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.loadBalancerRules.<a href="/src/api/resources/loadBalancerRules/client/Client.ts">removeVmsLoadBalancerRules</a>({ ...params }) -> void</code></summary>
<dl>
<dd>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.loadBalancerRules.removeVmsLoadBalancerRules({
    ruleId: "123e4567-e89b-12d3-a456-426614174000",
    body: {
        vmIds: ["123e4567-e89b-12d3-a456-426614174000"]
    }
});

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `AmericancloudApi.RemoveVmsLoadBalancerRulesRequest` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `LoadBalancerRulesClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

## egress-rules
<details><summary><code>client.egressRules.<a href="/src/api/resources/egressRules/client/Client.ts">listEgressRules</a>({ ...params }) -> AmericancloudApi.ListEgressRulesResponse</code></summary>
<dl>
<dd>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.egressRules.listEgressRules();

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `AmericancloudApi.ListEgressRulesRequest` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `EgressRulesClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.egressRules.<a href="/src/api/resources/egressRules/client/Client.ts">createEgressRules</a>({ ...params }) -> AmericancloudApi.EgressRuleResponseDto</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Adds an egress rule to an isolated network. The rule does the opposite of the default egress policy of the network, which `defaultEgressPolicy` of `GET /networks/isolated/{id}` shows. On an `allow` network, all outbound traffic is permitted and the rule blocks the traffic that it matches; on a `deny` network, all outbound traffic is blocked and the rule permits the traffic that it matches. `action` in the answer shows what the rule does, and is omitted when it is not known.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.egressRules.createEgressRules({
    protocol: "TCP"
});

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `AmericancloudApi.CreateEgressRuleDto` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `EgressRulesClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.egressRules.<a href="/src/api/resources/egressRules/client/Client.ts">listByNetworkEgressRules</a>({ ...params }) -> AmericancloudApi.ListByNetworkEgressRulesResponse</code></summary>
<dl>
<dd>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.egressRules.listByNetworkEgressRules({
    networkId: "123e4567-e89b-12d3-a456-426614174000"
});

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `AmericancloudApi.ListByNetworkEgressRulesRequest` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `EgressRulesClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.egressRules.<a href="/src/api/resources/egressRules/client/Client.ts">getEgressRules</a>({ ...params }) -> AmericancloudApi.EgressRuleResponseDto</code></summary>
<dl>
<dd>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.egressRules.getEgressRules({
    id: "123e4567-e89b-12d3-a456-426614174000"
});

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `AmericancloudApi.GetEgressRulesRequest` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `EgressRulesClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.egressRules.<a href="/src/api/resources/egressRules/client/Client.ts">updateEgressRules</a>({ ...params }) -> AmericancloudApi.EgressRuleResponseDto</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Replaces the egress rule with a new rule. A value that the request does not send keeps its present value. The answer holds the new rule, which has a new `id`, and the old `id` no longer exists: use the new `id` in later calls. If the update fails, read the egress rules of the network to see the result, because the rule can have a new `id` also then.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.egressRules.updateEgressRules({
    id: "123e4567-e89b-12d3-a456-426614174000"
});

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `AmericancloudApi.UpdateEgressRuleDto` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `EgressRulesClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.egressRules.<a href="/src/api/resources/egressRules/client/Client.ts">deleteEgressRules</a>({ ...params }) -> void</code></summary>
<dl>
<dd>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.egressRules.deleteEgressRules({
    id: "123e4567-e89b-12d3-a456-426614174000"
});

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `AmericancloudApi.DeleteEgressRulesRequest` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `EgressRulesClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

## network-acls
<details><summary><code>client.networkAcls.<a href="/src/api/resources/networkAcls/client/Client.ts">listListsNetworkAcls</a>({ ...params }) -> AmericancloudApi.ListListsNetworkAclsResponse</code></summary>
<dl>
<dd>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.networkAcls.listListsNetworkAcls();

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `AmericancloudApi.ListListsNetworkAclsRequest` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `NetworkAclsClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.networkAcls.<a href="/src/api/resources/networkAcls/client/Client.ts">createListNetworkAcls</a>({ ...params }) -> AmericancloudApi.NetworkAclListResponseDto</code></summary>
<dl>
<dd>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.networkAcls.createListNetworkAcls({
    name: "web-tier-acl",
    vpcId: "123e4567-e89b-12d3-a456-426614174000"
});

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `AmericancloudApi.CreateNetworkAclListDto` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `NetworkAclsClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.networkAcls.<a href="/src/api/resources/networkAcls/client/Client.ts">listListsByVpcNetworkAcls</a>({ ...params }) -> AmericancloudApi.ListListsByVpcNetworkAclsResponse</code></summary>
<dl>
<dd>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.networkAcls.listListsByVpcNetworkAcls({
    vpcId: "123e4567-e89b-12d3-a456-426614174000"
});

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `AmericancloudApi.ListListsByVpcNetworkAclsRequest` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `NetworkAclsClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.networkAcls.<a href="/src/api/resources/networkAcls/client/Client.ts">getListNetworkAcls</a>({ ...params }) -> AmericancloudApi.NetworkAclListResponseDto</code></summary>
<dl>
<dd>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.networkAcls.getListNetworkAcls({
    id: "123e4567-e89b-12d3-a456-426614174000"
});

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `AmericancloudApi.GetListNetworkAclsRequest` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `NetworkAclsClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.networkAcls.<a href="/src/api/resources/networkAcls/client/Client.ts">deleteListNetworkAcls</a>({ ...params }) -> void</code></summary>
<dl>
<dd>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.networkAcls.deleteListNetworkAcls({
    id: "123e4567-e89b-12d3-a456-426614174000"
});

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `AmericancloudApi.DeleteListNetworkAclsRequest` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `NetworkAclsClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.networkAcls.<a href="/src/api/resources/networkAcls/client/Client.ts">listRulesNetworkAcls</a>({ ...params }) -> AmericancloudApi.ListRulesNetworkAclsResponse</code></summary>
<dl>
<dd>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.networkAcls.listRulesNetworkAcls({
    listId: "123e4567-e89b-12d3-a456-426614174000"
});

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `AmericancloudApi.ListRulesNetworkAclsRequest` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `NetworkAclsClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.networkAcls.<a href="/src/api/resources/networkAcls/client/Client.ts">createRuleNetworkAcls</a>({ ...params }) -> AmericancloudApi.NetworkAclRuleResponseDto</code></summary>
<dl>
<dd>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.networkAcls.createRuleNetworkAcls({
    listId: "123e4567-e89b-12d3-a456-426614174000",
    cidrList: "0.0.0.0/0",
    protocol: "TCP",
    action: "Allow",
    trafficType: "Ingress"
});

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `AmericancloudApi.CreateNetworkAclRuleDto` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `NetworkAclsClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.networkAcls.<a href="/src/api/resources/networkAcls/client/Client.ts">getRuleNetworkAcls</a>({ ...params }) -> AmericancloudApi.NetworkAclRuleResponseDto</code></summary>
<dl>
<dd>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.networkAcls.getRuleNetworkAcls({
    id: "123e4567-e89b-12d3-a456-426614174000"
});

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `AmericancloudApi.GetRuleNetworkAclsRequest` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `NetworkAclsClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.networkAcls.<a href="/src/api/resources/networkAcls/client/Client.ts">deleteRuleNetworkAcls</a>({ ...params }) -> void</code></summary>
<dl>
<dd>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.networkAcls.deleteRuleNetworkAcls({
    id: "123e4567-e89b-12d3-a456-426614174000"
});

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `AmericancloudApi.DeleteRuleNetworkAclsRequest` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `NetworkAclsClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.networkAcls.<a href="/src/api/resources/networkAcls/client/Client.ts">replaceListNetworkAcls</a>({ ...params }) -> void</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Replaces the ACL List for a network with the specified ACL List
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.networkAcls.replaceListNetworkAcls({
    id: "123e4567-e89b-12d3-a456-426614174000",
    networkId: "123e4567-e89b-12d3-a456-426614174000"
});

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `AmericancloudApi.ReplaceNetworkAclListDto` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `NetworkAclsClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

## databases
<details><summary><code>client.databases.<a href="/src/api/resources/databases/client/Client.ts">listDatabases</a>({ ...params }) -> AmericancloudApi.ListDatabasesResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Returns all database clusters for the authenticated account.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.databases.listDatabases();

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `AmericancloudApi.ListDatabasesRequest` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `DatabasesClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.databases.<a href="/src/api/resources/databases/client/Client.ts">createDatabases</a>({ ...params }) -> AmericancloudApi.CreateClusterResponseDto</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Creates a new managed database cluster for the authenticated account.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.databases.createDatabases({
    dbClusterName: "production-db",
    regionId: "123e4567-e89b-12d3-a456-426614174000",
    tier: "standard",
    availabilityType: "single-node"
});

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `AmericancloudApi.CreateDatabaseClusterDto` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `DatabasesClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.databases.<a href="/src/api/resources/databases/client/Client.ts">getCostEstimateDatabases</a>({ ...params }) -> AmericancloudApi.DbsCostEstimateResponseDto</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Returns the estimated monthly cost for deploying a database. If user_cluster_id is provided, calculates the marginal cost on an existing cluster.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.databases.getCostEstimateDatabases({
    offeringId: "123e4567-e89b-12d3-a456-426614174000"
});

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `AmericancloudApi.GetCostEstimateDatabasesRequest` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `DatabasesClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.databases.<a href="/src/api/resources/databases/client/Client.ts">getDatabases</a>({ ...params }) -> AmericancloudApi.ClusterDetailResponseDto</code></summary>
<dl>
<dd>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.databases.getDatabases({
    clusterId: "123e4567-e89b-12d3-a456-426614174000"
});

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `AmericancloudApi.GetDatabasesRequest` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `DatabasesClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.databases.<a href="/src/api/resources/databases/client/Client.ts">deleteDatabases</a>({ ...params }) -> AmericancloudApi.ClusterActionResponseDto</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Permanently deletes a database cluster. This operation cannot be undone.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.databases.deleteDatabases({
    clusterId: "123e4567-e89b-12d3-a456-426614174000"
});

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `AmericancloudApi.DeleteDatabasesRequest` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `DatabasesClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.databases.<a href="/src/api/resources/databases/client/Client.ts">getStatusDatabases</a>({ ...params }) -> AmericancloudApi.ClusterStatusResponseDto</code></summary>
<dl>
<dd>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.databases.getStatusDatabases({
    clusterId: "123e4567-e89b-12d3-a456-426614174000"
});

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `AmericancloudApi.GetStatusDatabasesRequest` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `DatabasesClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.databases.<a href="/src/api/resources/databases/client/Client.ts">getConnectionDatabases</a>({ ...params }) -> AmericancloudApi.ConnectionInfoResponseDto</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Returns connection details for the database cluster. Requires the database manage permission.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.databases.getConnectionDatabases({
    clusterId: "123e4567-e89b-12d3-a456-426614174000",
    includePassword: "includePassword"
});

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `AmericancloudApi.GetConnectionDatabasesRequest` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `DatabasesClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.databases.<a href="/src/api/resources/databases/client/Client.ts">getOperationsDatabases</a>({ ...params }) -> AmericancloudApi.RecentOperationsResponseDto</code></summary>
<dl>
<dd>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.databases.getOperationsDatabases({
    clusterId: "123e4567-e89b-12d3-a456-426614174000"
});

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `AmericancloudApi.GetOperationsDatabasesRequest` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `DatabasesClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.databases.<a href="/src/api/resources/databases/client/Client.ts">startDatabases</a>({ ...params }) -> AmericancloudApi.ClusterActionResponseDto</code></summary>
<dl>
<dd>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.databases.startDatabases({
    clusterId: "123e4567-e89b-12d3-a456-426614174000"
});

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `AmericancloudApi.StartDatabasesRequest` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `DatabasesClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.databases.<a href="/src/api/resources/databases/client/Client.ts">stopDatabases</a>({ ...params }) -> AmericancloudApi.ClusterActionResponseDto</code></summary>
<dl>
<dd>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.databases.stopDatabases({
    clusterId: "123e4567-e89b-12d3-a456-426614174000"
});

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `AmericancloudApi.StopDatabasesRequest` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `DatabasesClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.databases.<a href="/src/api/resources/databases/client/Client.ts">resizeDatabases</a>({ ...params }) -> AmericancloudApi.ClusterActionResponseDto</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Changes the database cluster to a different offering or storage size.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.databases.resizeDatabases({
    clusterId: "123e4567-e89b-12d3-a456-426614174000",
    offeringId: "123e4567-e89b-12d3-a456-426614174000"
});

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `AmericancloudApi.ResizeDatabaseClusterDto` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `DatabasesClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.databases.<a href="/src/api/resources/databases/client/Client.ts">modifyLoadBalancerDatabases</a>({ ...params }) -> void</code></summary>
<dl>
<dd>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.databases.modifyLoadBalancerDatabases({
    clusterId: "123e4567-e89b-12d3-a456-426614174000",
    type: "public"
});

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `AmericancloudApi.ModifyLoadBalancerRequestDto` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `DatabasesClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.databases.<a href="/src/api/resources/databases/client/Client.ts">deleteLoadBalancerDatabases</a>({ ...params }) -> void</code></summary>
<dl>
<dd>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.databases.deleteLoadBalancerDatabases({
    clusterId: "123e4567-e89b-12d3-a456-426614174000",
    type: "public"
});

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `AmericancloudApi.DeleteLoadBalancerDatabasesRequest` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `DatabasesClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

## database-backups
<details><summary><code>client.databaseBackups.<a href="/src/api/resources/databaseBackups/client/Client.ts">setActiveRepoDatabaseBackups</a>({ ...params }) -> AmericancloudApi.BackupRepoUpdateResponseDto</code></summary>
<dl>
<dd>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.databaseBackups.setActiveRepoDatabaseBackups({
    clusterId: "123e4567-e89b-12d3-a456-426614174000",
    repoName: "primary-backup-repo"
});

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `AmericancloudApi.SetActiveBackupRepoRequestDto` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `DatabaseBackupsClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.databaseBackups.<a href="/src/api/resources/databaseBackups/client/Client.ts">listDatabaseBackups</a>({ ...params }) -> AmericancloudApi.BackupListResponseDto</code></summary>
<dl>
<dd>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.databaseBackups.listDatabaseBackups({
    clusterId: "123e4567-e89b-12d3-a456-426614174000"
});

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `AmericancloudApi.ListDatabaseBackupsRequest` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `DatabaseBackupsClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.databaseBackups.<a href="/src/api/resources/databaseBackups/client/Client.ts">triggerDatabaseBackups</a>({ ...params }) -> AmericancloudApi.BackupTriggerResponseDto</code></summary>
<dl>
<dd>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.databaseBackups.triggerDatabaseBackups({
    clusterId: "123e4567-e89b-12d3-a456-426614174000",
    backupMethod: "xtrabackup",
    backupPolicyName: "default-backup-policy",
    backupName: "manual-2026-05-29",
    retentionPeriod: "30d",
    deletionPolicy: "Delete"
});

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `AmericancloudApi.TriggerBackupRequestDto` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `DatabaseBackupsClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.databaseBackups.<a href="/src/api/resources/databaseBackups/client/Client.ts">getConfigDatabaseBackups</a>({ ...params }) -> AmericancloudApi.BackupClusterConfigResponseDto</code></summary>
<dl>
<dd>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.databaseBackups.getConfigDatabaseBackups({
    clusterId: "123e4567-e89b-12d3-a456-426614174000"
});

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `AmericancloudApi.GetConfigDatabaseBackupsRequest` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `DatabaseBackupsClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.databaseBackups.<a href="/src/api/resources/databaseBackups/client/Client.ts">updateConfigDatabaseBackups</a>({ ...params }) -> AmericancloudApi.BackupConfigUpdateResponseDto</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Enable or disable encryption of this cluster’s backups. When enabling, provide a passphrase; keep it safe, as it is required to restore the resulting backups.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.databaseBackups.updateConfigDatabaseBackups({
    clusterId: "123e4567-e89b-12d3-a456-426614174000",
    encryptionEnabled: true
});

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `AmericancloudApi.UpdateBackupConfigRequestDto` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `DatabaseBackupsClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.databaseBackups.<a href="/src/api/resources/databaseBackups/client/Client.ts">getScheduleDatabaseBackups</a>({ ...params }) -> AmericancloudApi.BackupScheduleListResponseDto</code></summary>
<dl>
<dd>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.databaseBackups.getScheduleDatabaseBackups({
    clusterId: "123e4567-e89b-12d3-a456-426614174000"
});

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `AmericancloudApi.GetScheduleDatabaseBackupsRequest` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `DatabaseBackupsClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.databaseBackups.<a href="/src/api/resources/databaseBackups/client/Client.ts">createScheduleDatabaseBackups</a>({ ...params }) -> AmericancloudApi.BackupRepoSetupResponseDto</code></summary>
<dl>
<dd>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.databaseBackups.createScheduleDatabaseBackups({
    clusterId: "123e4567-e89b-12d3-a456-426614174000",
    body: {
        scheduleName: "production-backups",
        backupPolicyName: "default-backup-policy",
        schedules: [{
                name: "nightly-full",
                backupMethod: "xtrabackup",
                cronExpression: "0 3 * * *"
            }],
        pitrEnabled: false
    }
});

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `AmericancloudApi.CreateScheduleDatabaseBackupsRequest` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `DatabaseBackupsClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.databaseBackups.<a href="/src/api/resources/databaseBackups/client/Client.ts">updateScheduleDatabaseBackups</a>({ ...params }) -> AmericancloudApi.BackupRepoUpdateResponseDto</code></summary>
<dl>
<dd>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.databaseBackups.updateScheduleDatabaseBackups({
    clusterId: "123e4567-e89b-12d3-a456-426614174000",
    body: {
        scheduleName: "production-backups",
        backupPolicyName: "default-backup-policy",
        schedules: [{
                name: "nightly-full",
                backupMethod: "xtrabackup",
                cronExpression: "0 3 * * *"
            }],
        pitrEnabled: false
    }
});

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `AmericancloudApi.UpdateScheduleDatabaseBackupsRequest` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `DatabaseBackupsClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.databaseBackups.<a href="/src/api/resources/databaseBackups/client/Client.ts">deleteScheduleDatabaseBackups</a>({ ...params }) -> AmericancloudApi.BackupRepoDeleteResponseDto</code></summary>
<dl>
<dd>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.databaseBackups.deleteScheduleDatabaseBackups({
    clusterId: "123e4567-e89b-12d3-a456-426614174000",
    schedule_name: "schedule_name"
});

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `AmericancloudApi.DeleteScheduleDatabaseBackupsRequest` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `DatabaseBackupsClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.databaseBackups.<a href="/src/api/resources/databaseBackups/client/Client.ts">getPolicyDatabaseBackups</a>({ ...params }) -> AmericancloudApi.BackupPolicyListResponseDto</code></summary>
<dl>
<dd>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.databaseBackups.getPolicyDatabaseBackups({
    clusterId: "123e4567-e89b-12d3-a456-426614174000"
});

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `AmericancloudApi.GetPolicyDatabaseBackupsRequest` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `DatabaseBackupsClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.databaseBackups.<a href="/src/api/resources/databaseBackups/client/Client.ts">getDatabaseBackups</a>({ ...params }) -> AmericancloudApi.BackupDetailsResponseDto</code></summary>
<dl>
<dd>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.databaseBackups.getDatabaseBackups({
    clusterId: "123e4567-e89b-12d3-a456-426614174000",
    backupName: "nightly-2026-05-28"
});

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `AmericancloudApi.GetDatabaseBackupsRequest` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `DatabaseBackupsClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.databaseBackups.<a href="/src/api/resources/databaseBackups/client/Client.ts">deleteDatabaseBackups</a>({ ...params }) -> AmericancloudApi.BackupDeleteResponseDto</code></summary>
<dl>
<dd>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.databaseBackups.deleteDatabaseBackups({
    clusterId: "123e4567-e89b-12d3-a456-426614174000",
    backupName: "nightly-2026-05-28"
});

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `AmericancloudApi.DeleteDatabaseBackupsRequest` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `DatabaseBackupsClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

## database-offerings
<details><summary><code>client.databaseOfferings.<a href="/src/api/resources/databaseOfferings/client/Client.ts">listDatabaseOfferings</a>({ ...params }) -> AmericancloudApi.ListDatabaseOfferingsResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Returns all active database offerings. Optionally filter by database type.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.databaseOfferings.listDatabaseOfferings();

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `AmericancloudApi.ListDatabaseOfferingsRequest` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `DatabaseOfferingsClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.databaseOfferings.<a href="/src/api/resources/databaseOfferings/client/Client.ts">getDatabaseOfferings</a>({ ...params }) -> AmericancloudApi.DatabaseOfferingResponseDto</code></summary>
<dl>
<dd>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.databaseOfferings.getDatabaseOfferings({
    offeringId: "123e4567-e89b-12d3-a456-426614174000"
});

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `AmericancloudApi.GetDatabaseOfferingsRequest` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `DatabaseOfferingsClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

## database-regions
<details><summary><code>client.databaseRegions.<a href="/src/api/resources/databaseRegions/client/Client.ts">listDatabaseRegions</a>() -> AmericancloudApi.DbaasRegionsResponseDto</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Returns all regions with their available infrastructure tiers.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.databaseRegions.listDatabaseRegions();

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**requestOptions:** `DatabaseRegionsClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

## database-infrastructure
<details><summary><code>client.databaseInfrastructure.<a href="/src/api/resources/databaseInfrastructure/client/Client.ts">listDatabaseInfrastructure</a>({ ...params }) -> AmericancloudApi.ListDatabaseInfrastructureResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Returns all infrastructure clusters for the authenticated account with their associated database clusters.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.databaseInfrastructure.listDatabaseInfrastructure();

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `AmericancloudApi.ListDatabaseInfrastructureRequest` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `DatabaseInfrastructureClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.databaseInfrastructure.<a href="/src/api/resources/databaseInfrastructure/client/Client.ts">getDatabaseInfrastructure</a>({ ...params }) -> void</code></summary>
<dl>
<dd>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.databaseInfrastructure.getDatabaseInfrastructure({
    userClusterId: "123e4567-e89b-12d3-a456-426614174000"
});

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `AmericancloudApi.GetDatabaseInfrastructureRequest` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `DatabaseInfrastructureClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.databaseInfrastructure.<a href="/src/api/resources/databaseInfrastructure/client/Client.ts">listBackupReposDatabaseInfrastructure</a>({ ...params }) -> AmericancloudApi.BackupRepoListResponseDto</code></summary>
<dl>
<dd>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.databaseInfrastructure.listBackupReposDatabaseInfrastructure({
    userClusterId: "123e4567-e89b-12d3-a456-426614174000"
});

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `AmericancloudApi.ListBackupReposDatabaseInfrastructureRequest` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `DatabaseInfrastructureClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.databaseInfrastructure.<a href="/src/api/resources/databaseInfrastructure/client/Client.ts">createBackupRepoDatabaseInfrastructure</a>({ ...params }) -> AmericancloudApi.BackupRepoSetupResponseDto</code></summary>
<dl>
<dd>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.databaseInfrastructure.createBackupRepoDatabaseInfrastructure({
    userClusterId: "123e4567-e89b-12d3-a456-426614174000",
    repoName: "primary-backup-repo",
    bucket: "my-storage-bucket",
    endpoint: "s3.example.com",
    accessKeyId: "AKIAIOSFODNN7EXAMPLE",
    accessKeySecret: "wJalrXUtnFEMI/K7MDENG/bPxRfiCYEXAMPLEKEY"
});

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `AmericancloudApi.SetupBackupRepoRequestDto` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `DatabaseInfrastructureClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.databaseInfrastructure.<a href="/src/api/resources/databaseInfrastructure/client/Client.ts">updateBackupRepoDatabaseInfrastructure</a>({ ...params }) -> AmericancloudApi.BackupRepoUpdateResponseDto</code></summary>
<dl>
<dd>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.databaseInfrastructure.updateBackupRepoDatabaseInfrastructure({
    userClusterId: "123e4567-e89b-12d3-a456-426614174000",
    repoName: "primary-backup-repo",
    bucket: "my-storage-bucket",
    endpoint: "s3.example.com",
    accessKeyId: "AKIAIOSFODNN7EXAMPLE",
    accessKeySecret: "wJalrXUtnFEMI/K7MDENG/bPxRfiCYEXAMPLEKEY"
});

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `AmericancloudApi.UpdateBackupRepoRequestDto` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `DatabaseInfrastructureClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.databaseInfrastructure.<a href="/src/api/resources/databaseInfrastructure/client/Client.ts">getBackupRepoDatabaseInfrastructure</a>({ ...params }) -> AmericancloudApi.BackupRepoStatusResponseDto</code></summary>
<dl>
<dd>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.databaseInfrastructure.getBackupRepoDatabaseInfrastructure({
    userClusterId: "123e4567-e89b-12d3-a456-426614174000",
    repoName: "primary-backup-repo"
});

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `AmericancloudApi.GetBackupRepoDatabaseInfrastructureRequest` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `DatabaseInfrastructureClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.databaseInfrastructure.<a href="/src/api/resources/databaseInfrastructure/client/Client.ts">deleteBackupRepoDatabaseInfrastructure</a>({ ...params }) -> AmericancloudApi.BackupRepoDeleteResponseDto</code></summary>
<dl>
<dd>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.databaseInfrastructure.deleteBackupRepoDatabaseInfrastructure({
    userClusterId: "123e4567-e89b-12d3-a456-426614174000",
    repoName: "primary-backup-repo"
});

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `AmericancloudApi.DeleteBackupRepoDatabaseInfrastructureRequest` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `DatabaseInfrastructureClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

## database-operations
<details><summary><code>client.databaseOperations.<a href="/src/api/resources/databaseOperations/client/Client.ts">getStatusDatabaseOperations</a>({ ...params }) -> AmericancloudApi.OperationStatusResponseDto</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Returns detailed status for a database operation including progress of child commands.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.databaseOperations.getStatusDatabaseOperations({
    correlationId: "123e4567-e89b-12d3-a456-426614174000"
});

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `AmericancloudApi.GetStatusDatabaseOperationsRequest` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `DatabaseOperationsClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

## ssh-keys
<details><summary><code>client.sshKeys.<a href="/src/api/resources/sshKeys/client/Client.ts">listSshKeys</a>({ ...params }) -> AmericancloudApi.ListSshKeysResponse</code></summary>
<dl>
<dd>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.sshKeys.listSshKeys();

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `AmericancloudApi.ListSshKeysRequest` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `SshKeysClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.sshKeys.<a href="/src/api/resources/sshKeys/client/Client.ts">createSshKeys</a>({ ...params }) -> AmericancloudApi.CreateSshKeyResponseDto</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

If publicKey is provided, registers your existing public key. If omitted, generates a new key pair and returns the private key (shown only once).
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.sshKeys.createSshKeys({
    name: "my-ssh-key"
});

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `AmericancloudApi.CreateSshKeyDto` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `SshKeysClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.sshKeys.<a href="/src/api/resources/sshKeys/client/Client.ts">deleteSshKeys</a>({ ...params }) -> void</code></summary>
<dl>
<dd>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.sshKeys.deleteSshKeys({
    name: "my-ssh-key"
});

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `AmericancloudApi.DeleteSshKeysRequest` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `SshKeysClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

## dns-zones
<details><summary><code>client.dnsZones.<a href="/src/api/resources/dnsZones/client/Client.ts">listDnsZones</a>({ ...params }) -> AmericancloudApi.ListDnsZonesResponse</code></summary>
<dl>
<dd>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.dnsZones.listDnsZones();

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `AmericancloudApi.ListDnsZonesRequest` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `DnsZonesClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.dnsZones.<a href="/src/api/resources/dnsZones/client/Client.ts">createDnsZones</a>({ ...params }) -> AmericancloudApi.ZoneResponseDto</code></summary>
<dl>
<dd>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.dnsZones.createDnsZones({
    name: "example.com"
});

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `AmericancloudApi.CreateZoneDto` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `DnsZonesClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.dnsZones.<a href="/src/api/resources/dnsZones/client/Client.ts">deleteDnsZones</a>({ ...params }) -> void</code></summary>
<dl>
<dd>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.dnsZones.deleteDnsZones({
    id: "123e4567-e89b-12d3-a456-426614174000"
});

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `AmericancloudApi.DeleteDnsZonesRequest` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `DnsZonesClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

## dns-records
<details><summary><code>client.dnsRecords.<a href="/src/api/resources/dnsRecords/client/Client.ts">listDnsRecords</a>({ ...params }) -> AmericancloudApi.ListDnsRecordsResponse</code></summary>
<dl>
<dd>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.dnsRecords.listDnsRecords({
    zoneId: "123e4567-e89b-12d3-a456-426614174000"
});

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `AmericancloudApi.ListDnsRecordsRequest` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `DnsRecordsClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.dnsRecords.<a href="/src/api/resources/dnsRecords/client/Client.ts">createDnsRecords</a>({ ...params }) -> AmericancloudApi.RecordResponseDto</code></summary>
<dl>
<dd>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.dnsRecords.createDnsRecords({
    zoneId: "123e4567-e89b-12d3-a456-426614174000",
    name: "www",
    type: "A",
    content: "93.184.216.34"
});

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `AmericancloudApi.CreateRecordDto` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `DnsRecordsClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.dnsRecords.<a href="/src/api/resources/dnsRecords/client/Client.ts">updateDnsRecords</a>({ ...params }) -> AmericancloudApi.RecordResponseDto</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Updates the record that `currentName` and `currentType` identify. When that name holds more than one value, send `currentContent` to select one. When several MX or SRV values have the same target, also send `currentPriority`, `currentWeight` and `currentPort`. When the update changes the name or the type, the record joins the values that the new name and type hold. A CNAME holds one value, so the update replaces the CNAME that the new name holds. An update that sends no `ttl` sets the TTL of the record to 14400 seconds. To keep the present TTL, send it again in `ttl`.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.dnsRecords.updateDnsRecords({
    zoneId: "123e4567-e89b-12d3-a456-426614174000",
    currentName: "www",
    currentType: "A",
    name: "www",
    type: "A",
    content: "93.184.216.34"
});

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `AmericancloudApi.UpdateRecordDto` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `DnsRecordsClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.dnsRecords.<a href="/src/api/resources/dnsRecords/client/Client.ts">deleteDnsRecords</a>({ ...params }) -> void</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Deletes the values that match all the fields of the body. A request with no body deletes all the values with that name and type. A CNAME has one value, so the request always deletes it.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.dnsRecords.deleteDnsRecords({
    zoneId: "123e4567-e89b-12d3-a456-426614174000",
    name: "www",
    type: "A"
});

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `AmericancloudApi.DeleteRecordBody` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `DnsRecordsClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

## kubernetes
<details><summary><code>client.kubernetes.<a href="/src/api/resources/kubernetes/client/Client.ts">listVersionsKubernetes</a>({ ...params }) -> AmericancloudApi.ListVersionsKubernetesResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Returns all available versions. If current_version is provided, returns only versions that are valid upgrade targets (higher version, max one minor version jump).
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.kubernetes.listVersionsKubernetes({
    current_version: "1.28.4"
});

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `AmericancloudApi.ListVersionsKubernetesRequest` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `KubernetesClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.kubernetes.<a href="/src/api/resources/kubernetes/client/Client.ts">listPackagesKubernetes</a>({ ...params }) -> AmericancloudApi.ListPackagesKubernetesResponse</code></summary>
<dl>
<dd>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.kubernetes.listPackagesKubernetes();

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `AmericancloudApi.ListPackagesKubernetesRequest` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `KubernetesClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.kubernetes.<a href="/src/api/resources/kubernetes/client/Client.ts">listClustersKubernetes</a>({ ...params }) -> AmericancloudApi.ListClustersKubernetesResponse</code></summary>
<dl>
<dd>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.kubernetes.listClustersKubernetes();

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `AmericancloudApi.ListClustersKubernetesRequest` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `KubernetesClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.kubernetes.<a href="/src/api/resources/kubernetes/client/Client.ts">getClusterKubernetes</a>({ ...params }) -> AmericancloudApi.KubernetesClusterResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Returns cluster details. Set details=true to include node instances and attached storage volumes.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.kubernetes.getClusterKubernetes({
    id: "123e4567-e89b-12d3-a456-426614174000",
    details: false
});

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `AmericancloudApi.GetClusterKubernetesRequest` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `KubernetesClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.kubernetes.<a href="/src/api/resources/kubernetes/client/Client.ts">deleteClusterKubernetes</a>({ ...params }) -> void</code></summary>
<dl>
<dd>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.kubernetes.deleteClusterKubernetes({
    id: "123e4567-e89b-12d3-a456-426614174000"
});

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `AmericancloudApi.DeleteClusterKubernetesRequest` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `KubernetesClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.kubernetes.<a href="/src/api/resources/kubernetes/client/Client.ts">createClusterKubernetes</a>({ ...params }) -> AmericancloudApi.KubernetesClusterResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Creates a new Kubernetes cluster for the authenticated account. To preview pricing without creating anything, use POST /kubernetes/cost-estimate.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.kubernetes.createClusterKubernetes({
    name: "my-cluster",
    "package": "basic",
    region: "us-west-0",
    version: "1.28.4",
    controlNodes: 1,
    workerNodes: 3
});

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `AmericancloudApi.CreateKubernetesClusterRequest` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `KubernetesClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.kubernetes.<a href="/src/api/resources/kubernetes/client/Client.ts">getCostEstimateKubernetes</a>({ ...params }) -> AmericancloudApi.CostEstimateResponseDto</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Returns the estimated cost for a cluster with the given configuration without creating it. Accepts the same body as create.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.kubernetes.getCostEstimateKubernetes({
    name: "my-cluster",
    "package": "basic",
    region: "us-west-0",
    version: "1.28.4",
    controlNodes: 1,
    workerNodes: 3
});

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `AmericancloudApi.CreateKubernetesClusterRequest` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `KubernetesClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.kubernetes.<a href="/src/api/resources/kubernetes/client/Client.ts">clusterPowerKubernetes</a>({ ...params }) -> void</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Start or stop a Kubernetes cluster
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.kubernetes.clusterPowerKubernetes({
    id: "123e4567-e89b-12d3-a456-426614174000",
    action: "start"
});

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `AmericancloudApi.ClusterPowerKubernetesRequest` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `KubernetesClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.kubernetes.<a href="/src/api/resources/kubernetes/client/Client.ts">getClusterConfigKubernetes</a>({ ...params }) -> AmericancloudApi.KubernetesConfigResponseDto</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Returns the kubeconfig file content for connecting to the cluster. The kubeconfig grants full access to the cluster, so this requires Kubernetes manage access (a read-write API key).
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.kubernetes.getClusterConfigKubernetes({
    id: "123e4567-e89b-12d3-a456-426614174000"
});

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `AmericancloudApi.GetClusterConfigKubernetesRequest` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `KubernetesClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.kubernetes.<a href="/src/api/resources/kubernetes/client/Client.ts">scaleClusterKubernetes</a>({ ...params }) -> void</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Scale worker nodes, or enable/disable autoscaling with min/max bounds. At least one parameter must be provided.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.kubernetes.scaleClusterKubernetes({
    id: "123e4567-e89b-12d3-a456-426614174000"
});

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `AmericancloudApi.ScaleKubernetesClusterRequest` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `KubernetesClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.kubernetes.<a href="/src/api/resources/kubernetes/client/Client.ts">upgradeClusterKubernetes</a>({ ...params }) -> void</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Upgrade to a newer Kubernetes version. Use GET /versions to list available versions.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.kubernetes.upgradeClusterKubernetes({
    id: "123e4567-e89b-12d3-a456-426614174000",
    version: "1.29.0"
});

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `AmericancloudApi.UpgradeKubernetesClusterRequest` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `KubernetesClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

## object-storage
<details><summary><code>client.objectStorage.<a href="/src/api/resources/objectStorage/client/Client.ts">listUnitsObjectStorage</a>({ ...params }) -> AmericancloudApi.ListUnitsObjectStorageResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Returns all non-deleted object storage units (UIDs) for the authenticated account
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.objectStorage.listUnitsObjectStorage({
    usage: false
});

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `AmericancloudApi.ListUnitsObjectStorageRequest` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `ObjectStorageClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.objectStorage.<a href="/src/api/resources/objectStorage/client/Client.ts">createUnitObjectStorage</a>({ ...params }) -> AmericancloudApi.ObjectStorageUnitDto</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Creates a new object storage unit for the authenticated account and returns it. The returned storageUnitId identifies the unit in all other object storage requests. To preview pricing without creating anything, use POST /object-storage/units/cost-estimate.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.objectStorage.createUnitObjectStorage({
    name: "prod-assets"
});

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `AmericancloudApi.CreateStorageUnitRequestDto` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `ObjectStorageClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.objectStorage.<a href="/src/api/resources/objectStorage/client/Client.ts">listBucketsObjectStorage</a>({ ...params }) -> AmericancloudApi.ListBucketsObjectStorageResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Returns all buckets and their statistics for the specified storage unit
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.objectStorage.listBucketsObjectStorage({
    storageUnitId: "tenant$user"
});

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `AmericancloudApi.ListBucketsObjectStorageRequest` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `ObjectStorageClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.objectStorage.<a href="/src/api/resources/objectStorage/client/Client.ts">createBucketObjectStorage</a>({ ...params }) -> AmericancloudApi.ObjectStorageSuccessResponseDto</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Creates a new bucket for the specified storage unit
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.objectStorage.createBucketObjectStorage({
    storageUnitId: "tenant$user",
    name: "my-storage-bucket"
});

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `AmericancloudApi.CreateBucketRequestDto` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `ObjectStorageClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.objectStorage.<a href="/src/api/resources/objectStorage/client/Client.ts">getKeysObjectStorage</a>({ ...params }) -> AmericancloudApi.AccessKeyDto</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Returns the oldest access key and secret key pair of the specified storage unit. To see every access key, list the access keys of the storage unit. Requires the object storage manage permission.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.objectStorage.getKeysObjectStorage({
    storageUnitId: "tenant$user"
});

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `AmericancloudApi.GetKeysObjectStorageRequest` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `ObjectStorageClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.objectStorage.<a href="/src/api/resources/objectStorage/client/Client.ts">listAccessKeysObjectStorage</a>({ ...params }) -> AmericancloudApi.ListAccessKeysObjectStorageResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Returns every access key of the storage unit, oldest first. All of the keys work at the same time, so you can move each client to a new key before you delete the old one.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.objectStorage.listAccessKeysObjectStorage({
    storageUnitId: "tenant$user"
});

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `AmericancloudApi.ListAccessKeysObjectStorageRequest` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `ObjectStorageClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.objectStorage.<a href="/src/api/resources/objectStorage/client/Client.ts">createAccessKeyObjectStorage</a>({ ...params }) -> AmericancloudApi.ObjectStorageAccessKeyDto</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Creates a new access key and secret key with the given label for the storage unit, and returns them. The existing keys continue to work. A storage unit can hold up to 10 access keys.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.objectStorage.createAccessKeyObjectStorage({
    storageUnitId: "tenant$user",
    label: "ci-deploy"
});

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `AmericancloudApi.CreateAccessKeyRequestDto` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `ObjectStorageClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.objectStorage.<a href="/src/api/resources/objectStorage/client/Client.ts">deleteAccessKeyObjectStorage</a>({ ...params }) -> void</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Deletes the access key. Requests signed with the key fail after this call. The other keys of the storage unit continue to work. A storage unit always keeps at least one access key.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.objectStorage.deleteAccessKeyObjectStorage({
    storageUnitId: "tenant$user",
    accessKey: "AKIAIOSFODNN7EXAMPLE"
});

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `AmericancloudApi.DeleteAccessKeyObjectStorageRequest` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `ObjectStorageClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.objectStorage.<a href="/src/api/resources/objectStorage/client/Client.ts">getCostEstimateObjectStorage</a>() -> AmericancloudApi.CostEstimateResponseDto</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Returns the estimated cost of an object storage unit without creating one.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.objectStorage.getCostEstimateObjectStorage();

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**requestOptions:** `ObjectStorageClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.objectStorage.<a href="/src/api/resources/objectStorage/client/Client.ts">setUserQuotaObjectStorage</a>({ ...params }) -> AmericancloudApi.ObjectStorageSuccessResponseDto</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Sets the user quota limit for the specified storage unit
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.objectStorage.setUserQuotaObjectStorage({
    storageUnitId: "tenant$user"
});

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `AmericancloudApi.SetUserQuotaRequestDto` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `ObjectStorageClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.objectStorage.<a href="/src/api/resources/objectStorage/client/Client.ts">setUsageAlertObjectStorage</a>({ ...params }) -> AmericancloudApi.ObjectStorageSuccessResponseDto</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Sets the usage level, in gigabytes, at which one email alert is sent for the storage unit. Send null to remove the alert. The alert does not limit storage. To limit storage, set a quota.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.objectStorage.setUsageAlertObjectStorage({
    storageUnitId: "tenant$user",
    thresholdGb: 200
});

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `AmericancloudApi.SetUsageAlertRequestDto` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `ObjectStorageClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.objectStorage.<a href="/src/api/resources/objectStorage/client/Client.ts">deleteUnitObjectStorage</a>({ ...params }) -> AmericancloudApi.ObjectStorageSuccessResponseDto</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Deletes an object storage unit
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.objectStorage.deleteUnitObjectStorage({
    storageUnitId: "tenant$user"
});

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `AmericancloudApi.DeleteUnitObjectStorageRequest` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `ObjectStorageClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.objectStorage.<a href="/src/api/resources/objectStorage/client/Client.ts">deleteBucketObjectStorage</a>({ ...params }) -> AmericancloudApi.ObjectStorageSuccessResponseDto</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Deletes a bucket from the specified storage unit
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.objectStorage.deleteBucketObjectStorage({
    storageUnitId: "tenant$user",
    bucketName: "my-bucket",
    purgeObjects: true
});

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `AmericancloudApi.DeleteBucketObjectStorageRequest` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `ObjectStorageClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

## block-storage
<details><summary><code>client.blockStorage.<a href="/src/api/resources/blockStorage/client/Client.ts">listBlockStorage</a>({ ...params }) -> AmericancloudApi.ListBlockStorageResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Returns block storage volumes for the authenticated account. Optionally filter by virtual machine.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.blockStorage.listBlockStorage();

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `AmericancloudApi.ListBlockStorageRequest` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `BlockStorageClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.blockStorage.<a href="/src/api/resources/blockStorage/client/Client.ts">createBlockStorage</a>({ ...params }) -> AmericancloudApi.VolumeResponseDto</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Creates a new block storage volume. To preview pricing without creating anything, use POST /storage/block-storage/cost-estimate.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.blockStorage.createBlockStorage({
    name: "my-block-storage",
    sizeGb: 100,
    region: "us-west-0"
});

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `AmericancloudApi.CreateVolumeDto` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `BlockStorageClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.blockStorage.<a href="/src/api/resources/blockStorage/client/Client.ts">getBlockStorage</a>({ ...params }) -> AmericancloudApi.VolumeResponseDto</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Returns details of a specific block storage volume
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.blockStorage.getBlockStorage({
    id: "123e4567-e89b-12d3-a456-426614174000"
});

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `AmericancloudApi.GetBlockStorageRequest` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `BlockStorageClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.blockStorage.<a href="/src/api/resources/blockStorage/client/Client.ts">deleteBlockStorage</a>({ ...params }) -> AmericancloudApi.VolumeDeletionResponseDto</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Deletes a block storage volume. This operation cannot be undone. Delete any snapshots of the volume before you delete the volume.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.blockStorage.deleteBlockStorage({
    id: "123e4567-e89b-12d3-a456-426614174000"
});

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `AmericancloudApi.DeleteBlockStorageRequest` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `BlockStorageClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.blockStorage.<a href="/src/api/resources/blockStorage/client/Client.ts">getCostEstimateBlockStorage</a>({ ...params }) -> AmericancloudApi.CostEstimateResponseDto</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Returns the estimated cost for a volume with the given specs without creating it. Accepts the same body as create.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.blockStorage.getCostEstimateBlockStorage({
    name: "my-block-storage",
    sizeGb: 100,
    region: "us-west-0"
});

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `AmericancloudApi.CreateVolumeDto` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `BlockStorageClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.blockStorage.<a href="/src/api/resources/blockStorage/client/Client.ts">attachBlockStorage</a>({ ...params }) -> AmericancloudApi.VolumeOperationResponseDto</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Attaches a volume to a specified virtual machine
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.blockStorage.attachBlockStorage({
    id: "123e4567-e89b-12d3-a456-426614174000",
    vmId: "f8d7e91c-f24d-4c21-b75e-4c7c5389c305"
});

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `AmericancloudApi.AttachVolumeDto` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `BlockStorageClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.blockStorage.<a href="/src/api/resources/blockStorage/client/Client.ts">detachBlockStorage</a>({ ...params }) -> AmericancloudApi.VolumeOperationResponseDto</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Detaches a volume from its currently attached virtual machine
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.blockStorage.detachBlockStorage({
    id: "123e4567-e89b-12d3-a456-426614174000"
});

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `AmericancloudApi.DetachBlockStorageRequest` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `BlockStorageClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.blockStorage.<a href="/src/api/resources/blockStorage/client/Client.ts">resizeBlockStorage</a>({ ...params }) -> AmericancloudApi.VolumeOperationResponseDto</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Increases the size of a block storage volume. The new size must be larger than the current size.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.blockStorage.resizeBlockStorage({
    id: "123e4567-e89b-12d3-a456-426614174000",
    sizeGb: 200
});

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `AmericancloudApi.ResizeVolumeDto` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `BlockStorageClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.blockStorage.<a href="/src/api/resources/blockStorage/client/Client.ts">listSnapshotsBlockStorage</a>({ ...params }) -> AmericancloudApi.ListSnapshotsBlockStorageResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Returns all snapshots for the specified volume.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.blockStorage.listSnapshotsBlockStorage({
    id: "123e4567-e89b-12d3-a456-426614174000"
});

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `AmericancloudApi.ListSnapshotsBlockStorageRequest` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `BlockStorageClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

## snapshots
<details><summary><code>client.snapshots.<a href="/src/api/resources/snapshots/client/Client.ts">listSnapshots</a>({ ...params }) -> AmericancloudApi.ListSnapshotsResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Returns all snapshots for the authenticated account
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.snapshots.listSnapshots();

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `AmericancloudApi.ListSnapshotsRequest` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `SnapshotsClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.snapshots.<a href="/src/api/resources/snapshots/client/Client.ts">createSnapshots</a>({ ...params }) -> AmericancloudApi.SnapshotResponseDto</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Creates a new snapshot from a block storage volume. To preview pricing without creating anything, use POST /storage/snapshots/cost-estimate.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.snapshots.createSnapshots({
    volumeId: "vol-123456",
    name: "my-data-snapshot",
    type: "DataDisk"
});

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `AmericancloudApi.CreateSnapshotDto` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `SnapshotsClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.snapshots.<a href="/src/api/resources/snapshots/client/Client.ts">getSnapshots</a>({ ...params }) -> AmericancloudApi.SnapshotResponseDto</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Returns details of a specific snapshot
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.snapshots.getSnapshots({
    id: "123e4567-e89b-12d3-a456-426614174000"
});

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `AmericancloudApi.GetSnapshotsRequest` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `SnapshotsClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.snapshots.<a href="/src/api/resources/snapshots/client/Client.ts">deleteSnapshots</a>({ ...params }) -> AmericancloudApi.SnapshotOperationResponseDto</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Deletes a snapshot. This operation cannot be undone.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.snapshots.deleteSnapshots({
    id: "123e4567-e89b-12d3-a456-426614174000"
});

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `AmericancloudApi.DeleteSnapshotsRequest` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `SnapshotsClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.snapshots.<a href="/src/api/resources/snapshots/client/Client.ts">getCostEstimateSnapshots</a>({ ...params }) -> AmericancloudApi.CostEstimateResponseDto</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Returns the estimated cost for a snapshot of the given volume without creating it. Accepts the same body as create.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.snapshots.getCostEstimateSnapshots({
    volumeId: "vol-123456",
    name: "my-data-snapshot",
    type: "DataDisk"
});

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `AmericancloudApi.CreateSnapshotDto` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `SnapshotsClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.snapshots.<a href="/src/api/resources/snapshots/client/Client.ts">revertSnapshots</a>({ ...params }) -> AmericancloudApi.SnapshotOperationResponseDto</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Reverts the volume associated with this snapshot to its point-in-time state.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.snapshots.revertSnapshots({
    id: "123e4567-e89b-12d3-a456-426614174000"
});

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `AmericancloudApi.RevertSnapshotsRequest` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `SnapshotsClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.snapshots.<a href="/src/api/resources/snapshots/client/Client.ts">createSnapshotVm</a>({ ...params }) -> AmericancloudApi.CreateVmResponseDto</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Creates a new virtual machine from a root disk snapshot. The image and region are taken from the snapshot — do not pass them in the body. Returns at once with status creating; the VM becomes available a short time later.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.snapshots.createSnapshotVm({
    id: "123e4567-e89b-12d3-a456-426614174000",
    name: "restored-vm",
    vmPackage: "standard-custom",
    vmSpecs: {
        vcpu: 2,
        memoryMb: 2048,
        rootDiskGb: 50
    },
    subscriptionPeriod: "hourly"
});

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `AmericancloudApi.CreateSnapshotVmDto` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `SnapshotsClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

## whoami
<details><summary><code>client.whoami.<a href="/src/api/resources/whoami/client/Client.ts">getWhoami</a>() -> AmericancloudApi.WhoamiDto</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Returns the kind of credential, the account, and the permissions that the credential has now. For an API token, also its name, last four characters, expiry and last use.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.whoami.getWhoami();

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**requestOptions:** `WhoamiClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

## wordpress
<details><summary><code>client.wordpress.<a href="/src/api/resources/wordpress/client/Client.ts">getWordpress</a>() -> AmericancloudApi.WordPressInstanceDto</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Returns the active WordPress instance for the account. Returns 404 if the account has no WordPress instance.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.wordpress.getWordpress();

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**requestOptions:** `WordpressClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.wordpress.<a href="/src/api/resources/wordpress/client/Client.ts">createWordpress</a>({ ...params }) -> AmericancloudApi.WordPressSuccessResponseDto</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Creates a new WordPress hosting instance for the authenticated account. To preview pricing without creating anything, use POST /wordpress/cost-estimate.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.wordpress.createWordpress({
    packageLabel: "wordpress-10"
});

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `AmericancloudApi.CreateWordPressDto` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `WordpressClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.wordpress.<a href="/src/api/resources/wordpress/client/Client.ts">cancelWordpress</a>() -> AmericancloudApi.WordPressSuccessResponseDto</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Cancels and removes the WordPress instance for the authenticated account
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.wordpress.cancelWordpress();

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**requestOptions:** `WordpressClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.wordpress.<a href="/src/api/resources/wordpress/client/Client.ts">getCostEstimateWordpress</a>({ ...params }) -> AmericancloudApi.CostEstimateResponseDto</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Returns the estimated cost for a WordPress instance on the given package without creating it. Accepts the same body as create.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.wordpress.getCostEstimateWordpress({
    packageLabel: "wordpress-10"
});

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `AmericancloudApi.CreateWordPressDto` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `WordpressClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.wordpress.<a href="/src/api/resources/wordpress/client/Client.ts">updatePasswordWordpress</a>({ ...params }) -> AmericancloudApi.WordPressSuccessResponseDto</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Updates the password for the WordPress hosting account
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.wordpress.updatePasswordWordpress({
    newPassword: "newPassword"
});

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `AmericancloudApi.UpdatePasswordDto` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `WordpressClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.wordpress.<a href="/src/api/resources/wordpress/client/Client.ts">createSessionWordpress</a>() -> AmericancloudApi.SessionResponseDto</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Creates a login session URL for managing your WordPress hosting
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.wordpress.createSessionWordpress();

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**requestOptions:** `WordpressClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.wordpress.<a href="/src/api/resources/wordpress/client/Client.ts">getQuotaWordpress</a>() -> AmericancloudApi.QuotaInfoDto</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Returns disk and resource quota information for the WordPress instance
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.wordpress.getQuotaWordpress();

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**requestOptions:** `WordpressClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.wordpress.<a href="/src/api/resources/wordpress/client/Client.ts">getMaxInstancesWordpress</a>() -> AmericancloudApi.MaxInstancesDto</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Returns the maximum number of WordPress sites allowed for the current package
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.wordpress.getMaxInstancesWordpress();

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**requestOptions:** `WordpressClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.wordpress.<a href="/src/api/resources/wordpress/client/Client.ts">listWebsitesWordpress</a>() -> AmericancloudApi.WebsitesDto</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Returns a list of all WordPress websites/sites for the account
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.wordpress.listWebsitesWordpress();

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**requestOptions:** `WordpressClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.wordpress.<a href="/src/api/resources/wordpress/client/Client.ts">getBandwidthWordpress</a>() -> AmericancloudApi.BandwidthDto</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Returns bandwidth usage statistics for the WordPress instance
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.wordpress.getBandwidthWordpress();

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**requestOptions:** `WordpressClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.wordpress.<a href="/src/api/resources/wordpress/client/Client.ts">getNameserversWordpress</a>() -> AmericancloudApi.NameserversDto</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Returns the nameserver addresses for the WordPress hosting server
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.wordpress.getNameserversWordpress();

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**requestOptions:** `WordpressClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.wordpress.<a href="/src/api/resources/wordpress/client/Client.ts">getChangePackageEstimateWordpress</a>({ ...params }) -> AmericancloudApi.ChangePackageEstimateDto</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Returns the prorated charge for moving to a different package, without changing anything. The charge covers the remainder of the current billing period and reflects any account discount.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.wordpress.getChangePackageEstimateWordpress({
    packageLabel: "wordpress-25"
});

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `AmericancloudApi.ChangePackageDto` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `WordpressClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.wordpress.<a href="/src/api/resources/wordpress/client/Client.ts">changePackageWordpress</a>({ ...params }) -> AmericancloudApi.WordPressSuccessResponseDto</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Upgrades the WordPress instance to a higher tier package/plan
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.wordpress.changePackageWordpress({
    packageLabel: "wordpress-25"
});

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `AmericancloudApi.ChangePackageDto` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `WordpressClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.wordpress.<a href="/src/api/resources/wordpress/client/Client.ts">listPackagesWordpress</a>({ ...params }) -> AmericancloudApi.ListPackagesWordpressResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Returns all available WordPress hosting packages/plans
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.wordpress.listPackagesWordpress();

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `AmericancloudApi.ListPackagesWordpressRequest` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `WordpressClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.wordpress.<a href="/src/api/resources/wordpress/client/Client.ts">getCurrentPackageWordpress</a>() -> AmericancloudApi.WordPressPackageDto</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Returns the current package for the account's WordPress instance
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.wordpress.getCurrentPackageWordpress();

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**requestOptions:** `WordpressClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.wordpress.<a href="/src/api/resources/wordpress/client/Client.ts">listUpgradePackagesWordpress</a>({ ...params }) -> AmericancloudApi.ListUpgradePackagesWordpressResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Returns packages available for upgrade (higher tier than current)
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.wordpress.listUpgradePackagesWordpress();

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `AmericancloudApi.ListUpgradePackagesWordpressRequest` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `WordpressClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>


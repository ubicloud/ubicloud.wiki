# What happens in the E2E CI at our github repo?

It runs `bin/ci`, which requires setting the following environment variables:

* HETZNER_USER
* HETZNER_PASSWORD
* CI_HETZNER_SACRIFICIAL_SERVER_ID

It will create an instance of `Prog::Test::HetznerServer`, which will automatically reimage the Hetzner instance with Id equal to `CI_HETZNER_SACRIFICIAL_SERVER_ID` & then will create instances of `Prog::Test::VmGroup` to run the actual tests.

This is not very good for the development environment, since:

* Each iteration will take about 30 minutes
* It will try to download github os images, which 3rd party developers don't access to

# Running VmGroup tests directly

Note that E2E tests require some images to run. So, either use `Prog::Vm::HostNexus.assemble(..., default_boot_images: ["ubuntu-jammy", "almalinux-9], ...)"`, or download them after preparing the host:

```
> vmh.download_boot_image("almalinux-9", version: Config.almalinux_9_version)
> vmh.download_boot_image("ubuntu-jammy", version: Config.ubuntu_jammy_version)
```

Start the VmGroup tests using:

```
> st = Prog::Test::VmGroup.assemble(test_reboot: false, boot_images: vmh.boot_images.map { |x| x.name })
```

This will create some VMs, and then will run some commands inside them to verify they're functioning as expected, and then will destroy them.

You can monitor its progress using `[st.reload].map { |x| [x.prog, x.label] }`.

Eventually the strand will pop, so `st.reload` will cause `Sequel::NoExistingObject: Record not found`, and tests have finished at that point.

This should finish in about 6-7 minutes.

## Tests being stuck

When I tried, sometimes tests were being stuck, respirate was throwing nil reference exceptions, `Test::VmGroup` was stuck in `wait_vms` state, and `Vnet::RekeyNicTunnel` prog was stuck in `setup_inbound` state:

```
> Strand.all.map { |x| [x.ubid, x.prog, x.label] }
=> [["st069y3ywcy26jy38vy36e4jq8", "Test::VmGroup", "wait_vms"],                    
 ["stcheckzvsageza1ertszzzzza", "CheckUsageAlerts", "wait"],                         
 ["stres01vee4b10ck0dnsnamesz", "ResolveGloballyBlockedDnsnames", "wait"],            
 ["strede11verg1th0bfa110reaz", "RedeliverGithubFailures", "wait"],            
 ["st10g0vmh0st0vt111zat10nzz", "LogVmHostUtilizations", "wait"],                                                                                                                             
 ["stexp1repr0ject1nv1tat10na", "ExpireProjectInvitations", "wait"],                           
 ["pamka3q7857e7q3wtsa8pt0hrc", "PageNexus", "wait"],                                          
 ["ps74twax9w8j0mjvr7essdqbsk", "Vnet::SubnetNexus", "wait_inbound_setup"],                    
 ["vmk8tmatqy666qfardbp5r8abg", "Vm::Nexus", "wait"],                                                                                                                                         
 ["psmkx9pdyehy6jzc2hy595eyv1", "Vnet::SubnetNexus", "wait"],                                                                                                                                 
 ["vhmgpjyqezre7gm16qbsrgs0gz", "Vm::HostNexus", "wait"],                                      
 ["vmcbexe57y1a7jzd4hpqb0zc3x", "Vm::Nexus", "start"],                                         
 ["vmej3hcjggst7kv6mhegtsnrgk", "Vm::Nexus", "start"],                                         
 ["ncc5pm4t1ydt3nrpd816dcdg8k", "Vnet::RekeyNicTunnel", "setup_inbound"],                                                                                                                     
 ["nchzzse1s72j3h0dyaqbr8hxcd", "Vnet::NicNexus", "wait_setup"],               
 ["nchs79sf68jp1qv2cc95ekj910", "Vnet::RekeyNicTunnel", "setup_inbound"]]
```

This needs to be fixed properly, but as work-around, redoing everything few times got me unstuck:

```
> Vm.all.each { |x| x.incr_destroy }
> PrivateSubnet.all.each { |x| x.incr_destroy }
> Strand.where(prog:"Test::VmGroup").destroy
> st = Prog::Test::VmGroup.assemble(test_reboot: false)
```

For the record, the exception was
```
NoMethodError: undefined method `netmask' for nil:NilClass
from /home/hadi/projects/ubicloud/prog/vnet/rekey_nic_tunnel.rb:131:in `subdivide_network'
```
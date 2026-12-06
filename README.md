# Azure VMSS Auto-scale Validation Lab

Before deploying a production workload onto an Azure Virtual Machine Scale Set (VMSS), it is necessary to configure scaling rules for that VMSS, and validate those rules with a stress-test. Relying on auto-scaling rules without testing them beforehand can lead to unforeseen failures, resulting in loss of revenue or customer trust. Imagine, for example, deploying a ticket-sales platform to a VMSS with untested auto-scaling rules: a surge in demand created by an upcoming concert for a popular artist, paired with these misconfigured rules, could cause the platform to crash when it is needed most.

This lab validates the scale-out behaviour of a VMSS by using the Linux command line to create artificial stress on the VM CPU.

## Initial State and Auto-scale Rules

To begin with, there is only 1 VM in the VMSS. One is the minimum number of VMs that must always be present in the scale set.

![Instances Before Test](instances_BEFORE.png)

The rules are configured so that when the VM instance in the VMSS exceeds an average of 70% of its CPU usage, a new VM instance is added. This is a way of achieving horizontal scaling. When CPU usage drops below 50% of its average, a VM instance is taken away. A "buffer" of 20% between the two limits has been added to prevent instances from constantly spinning up and winding down due to transient fluctuations. 

![Autoscale Rules](whole-rule.png)

## Inducing CPU Stress

To induce artificial stress, I SSH'd into the VM instance and ran these commands from cmd:

``` bash
# connect to the vm
ssh user@instance-public-ip 
# update packages
sudo apt update
# install the stress tester
sudo apt install stress
# simulate stress on the CPU
sudo stress --cpu 1000
```

The terminal confirmed that the stress-test on the CPU is underway

![Stress Test of CPU has Began](shell3.png)

## Verifying Scale-Out

After ~ 10 minutes a new VM instance appeared in the VMSS

![New VM Instance](new-instance.png)

## Ending The Test And Validating Scale-In

With the auto-scale rule now validated under stress, I killed the simulation by running this command back in the terminal:

``` bash
# kill stress-test
sudo pkill stress
```

On the VMSS Metrics pane, we can see the trajectory, where CPU usage spiked after the stress-test began, and went back down when it ended.

![Overall CPU Trajectory](overall_trajectory_cpu_usage.png)

The number of VM instances then went down to 1 again once this stress subsided, validating the scale-down rule.

![Scaled Back to One](back-to-one.png)

AutoScaling-VMSS-Azure


# HW3 answers

Fill in this file and hand it in with your code (your HW1 and HW2
answers stay in answers.md and answers-hw2.md). Replace each
`(your answer)` with two or three sentences. Keep the question numbers
(part.question), and do not delete the questions.

- **Name:** Rushan Shaikh
- **Machine and environment you tested on** (QEMU with or without KVM, or Bochs): local linux machine with QEMU 10.0.13
- **How far did you get?** (for example "the guest boots to a shell", or "stuck in part 4"): the guest boots to shell finally. 


## Part 1: A guest in ring 3

### Question 1.1

> In 64-bit mode the guest kernel cannot run in ring 1 (see "Why not ring 1?"). Suppose it did anyway, with the same shadow page tables. Name one piece of host memory it could then read or write that it cannot from ring 3, and the SDM rule that allows it.

**Answer:** A guest kernel in ring 1 could read or write the host kernel's GDT, and IDT. The SDM rule that allows it is determination of access rights. 

### Question 1.2

> The guest kernel is linked at 4 TB. What would go wrong if it kept the host's `KERNBASE`, 8 TB, and the hypervisor mapped it there in the shadows? Think of the first trap from the guest.

**Answer:** The first trap from the guest would land on guest memory instead of the host's handlers.

### Question 1.3

> `pv_enter()` points `TSS.RSP0` just below its own frame. Suppose it left `RSP0` at the top of the kernel stack. Describe what the guest's first exit would overwrite and what would happen when `pv_exit` returns.

**Answer:** The guest's first trap frame would be written over the frames of trap(), syscall(), sys_pvrun(), pvrun(), pvloop() and pv_enter(). When pv_exit returns, it would pop saved registers and return addresses from overwritten data.

### Question 1.4

> A host timer tick arrives while the guest runs. List, in order, the functions it passes through in the host kernel until the guest runs again, and say why `pvhandle()` calls `yield()` for it.

**Answer:** First, it passes through trap() then pvexit(), pvloop(), then pvhandle() calls yield(), and finally pvloop() enters the guest again via pv_enter(). pvhandle() calls yield() to give other host processes a turn to run.

### Question 1.5

> The hypercall gate has DPL 3, so the guest's user programs can reach it as well as the guest's kernel. Why can't the hypervisor simply give the gate DPL 1 or 2 and let only the guest kernel through? (Which CPL does the guest kernel run at?)

**Answer:** A gate with DPL 1 or 2 would reject an INT from CPL 3, so the guest kernel itself could not make hypercalls. The guest kernel runs at CPL 3.

## Part 2: Shadow page tables

### Question 2.1

> `pvfill()` gives every shadow entry `PTE_U`, including the guest kernel's pages. What keeps the guest's user programs from reading the guest kernel's memory? What would they be able to do if `pvfill()` skipped the mode check in step 3 of the contract? Give an example with xv6's `struct proc`.

**Answer:** The guest kernel's pages are not in the shadow[1], so guest user's program cannot read guest kernel's memory. It could then read or write the guest's struct proc, for example changing its own pid.

### Question 2.2

> In the stats line at the beginning of this handout, the guest made 144 `CR3` loads and took 10907 shadow fills, about 75 per load. Most of these refill the guest kernel's own mappings, which are the same in every one of the guest's page tables. Propose a way to keep them across a `CR3` load. What must the guest promise for it to be correct, and which feature of the real CPU does the same (SDM 5.10.2.4)?

**Answer:** Maybe the guest kernel's mappings could be kept in a shadow that is reused across CR3 loads, instead of emptying everything? I think the guest would have to promise synchronized kernel mappings for every page table.

### Question 2.3

> Suppose `pvwalk()` did not check the table addresses in the guest's entries. Describe what a malicious guest kernel could write in its page tables to make the host read memory outside the guest, and what the host would do with what it read.

**Answer:** The guest could put a table address above 32 MB in an entry. The host would then read some other kernel data and can jump to sensitive data.

### Question 2.4

> A guest user program reads the byte at 0x40000100000, the guest kernel's first page. Follow the access step by step, from the CPU's fault to the guest kernel's message that kills the program: which shadow is loaded, why it has no entry, what `pvwalk()` and `pvfill()` return, and what `pvhandle()` does next. (Part 4 delivers the fault; you can answer from `pvhandle()`'s code.)

**Answer:** shadow[1] is loaded, but it has no entry for 0x40000100000 because the guest kernel mapping was never copied into the user shadow. pvwalk() succeeds, but pvfill() returns -1. pvhandle() writes the address to pvcpu.cr2 and pvtrap() delivers page fault 14 with error 4.

## Part 3: Paravirtualizing the guest kernel

### Question 3.1

> xv6 reads `IF` with `readrflags()` in `mycpu()`, `pushcli()`, `popcli()` and `sched()`. For each, say what would go wrong in the guest with the native version, as if the others had been fixed. Why does the same code work in the host kernel?

**Answer:** PUSHF will return the real RFLAGS. mycpu(), popcli() and sched() would then panic because IF is set. ALso pushcli() would save 1 instead of the guest's virtual IF. The same code works in the host because PUSHF reads the real IF that cli() and sti() change.

### Question 3.2

> `cli()` makes no hypercall. How and when does the hypervisor learn that the guest's interrupts are off? Suppose it delivered the timer interrupt anyway while the guest holds `ptable.lock` in `scheduler()`. What would the guest's timer handler do, and how would the guest fail?

**Answer:** The hypervisor learns the guest's interrupt state when pvintr() checks the shared value before delivering an interrupt. For a delivered timer interrupt, trap() would call wakeup() to acquire the lock again. The guest would fail with a panic "acquire".

### Question 3.3

> Suppose `sti()` did not check `pvcpu.pending`. Which interrupts would wait, and for how long at most? Think of a disk request in Part 5: the device finishes it and raises IRQ 14 while the guest is inside `iderw()`, holding `disk.lock`. Which programs in the guest would get slower, and by how much per request?

**Answer:** The interrupts arrived with vif not set would wait until the guest's next exit, up to one host tick. Every program that waits for the disk gets slower by up to one host tick.

### Question 3.4

> `MOV` from `CR2` is privileged, so `rcr2()` must change anyway. But suppose it were not: would the guest's page-fault handler read the right address from the real `CR2`? Think of what happens between the guest's fault and the moment its handler reads `CR2`, right after a `CR3` load emptied the shadows.

**Answer:** I think the answer is no, because the real CR2 would not hold the guest's fault address. The shadow fills and the CR3 load happen in between, and they could fault again and overwrite it. I'm not sure that's what the question is getting at, though.

## Part 4: Traps and interrupts

### Question 4.1

> `pviret()` keeps only the `FL_GUEST` bits of the guest's `rflags` and forces `FL_IF` on. Name two bits outside `FL_GUEST` that a guest could set if `pviret()` copied `rflags` unmasked, and what each would let it do to the host. Why must `IF` be forced on, rather than copied?

**Answer:** First, with IOPL the guest could execute I/O instructions and CLI/STI directly, and with IF it could turn off the host's interrupts. IF must be forced on rather than copied because the next entry's IRETQ runs at CPL 0, and real IF must always stay 1.

### Question 4.2

> A program in the guest executes `int $0x82` with `rax` = 5 and `rdi` = the guest-physical address of a page table it built in its own memory. What does the hypervisor do, and what does the guest kernel print? Why is the error code 1042, and what would happen if `pvhcall()` served the hypercall instead?

**Answer:** pvhcall() refuses to serve HC_LCR3 and calls pvtrap() to deliver a general-protection fault. The guest prints pid ...: trap 13 err 1042, marks the process killed, and exits. The error is 1042 because 0x82 * 8 + 2. If pvhcall() served it, it can break isolation by mapping a page to kernel's memory.

### Question 4.3

> `pvtrap()` builds the frame on `pv.kstack` for a trap from the guest's user mode, but on the current stack for a trap from its kernel mode. Describe what would go wrong if it always used `pv.kstack`, with a timer interrupt that arrives while the guest kernel runs a system call.

**Answer:** A timer interrupt that arrives during a system call would write its frame at the top of the kernel stack, over the system call's own frame. This would corrupt the frame of the system call in progress. 

### Question 4.4

> The hypervisor delivers interrupts only when it enters the guest. You type a key while the guest runs a program that loops in user mode without system calls. Which exit lets the guest see the key, and what is the longest it can take? Why is there no such delay for the disk interrupt that `runpv` raises in Part 5?

**Answer:** The host timer tick lets the guest see the key, and the delay can be up to one host tick (10 ms). runpv raises the disk interrupt with pvinject() while the guest is already stopped in an exit to runpv, so there is no such delay.

## Part 5: A virtio disk

### Question 5.1

> Count the exits for one 512-byte block in HW2 (xv6's IDE driver, `idestart()` and `ideintr()`, against `runxv6`) and in HW3. Then use the stats line above: what fraction of all exits went to `runpv`, and what was most of the rest?

**Answer:** In HW2 one 512-byte block costs 10 exits to runxv6. In HW3 it costs three exits to runpv: the QUEUE_NOTIFY write, the INTERRUPT_STATUS read and the INTERRUPT_ACK write. Therefore 160 of 17341 exits went to runpv, and most of the rest were shadow fills.

### Question 5.2

> `dorequest()` copies each descriptor out of guest memory once. Suppose a device ran on another CPU while the guest kept running, and it read `d[1].len` from guest memory once for the range check and once more for the copy. Describe how a malicious guest kernel would use that to make the device write outside the disk image. Why is our `runpv` safe from it even if it read twice?

**Answer:** A malicious guest could pass the range check with a small d[1].len and then change it in guest memory before the device's second read. The device would then copy with a huge length and write outside the disk image. Our runpv is safe because it runs only while the guest is stopped.

### Question 5.3

> A bug in `dorequest()` (say, no range check) lets the guest write anywhere in `runpv`'s memory. What is the worst the guest can do to the host then, and which check in the kernel stops it there? Compare with a device model that runs inside the host kernel, as KVM's `vhost` drivers do: what would the same bug allow, and why do hypervisors accept that risk?

**Answer:** The guest could write anywhere in runpv's own memory, but runpv is a user process, so the damage is confined to it.

### Question 5.4

> `iderw()` writes the available ring entry, then increments `avail.idx`, with barriers. Our device runs only while the guest is stopped. Would the driver still work without the barriers, or with the two stores swapped? Describe a device for which it would not, and what it would do wrong.

**Answer:** Yes, it would work becaue the device runs only when the guest is stopped. A device running at the same time as the guest, on another CPU, could see the new avail.idx before the ring entry is written. It would then take a garbage value and run a wrong request.

### Question 5.5

> When `viowrite(VIRTIO_MMIO_QUEUE_NOTIFY, 0)` returns, our device has already finished the request. Could `iderw()` read the used ring right then, and skip the interrupt and its two exits? What would the driver then assume about the device, and which real devices would break it?

**Answer:** Yes, iderw() could read the used ring right then for synchronous devices, but it would probably break asynchronous devices, like a network card maybe. I'm not certain which specific ones.

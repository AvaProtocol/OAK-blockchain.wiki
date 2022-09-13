# Overview

OAK now supports a new scheduling extrinsic called Dynamic Dispatch. This extrinsic allows you to schedule a call to be dispatched at a later date/time. This extrinsic allows a user to schedule any extrinsic from the pallets OAK allows. OAK's goal is for the Dynamic Dispatch extrinsic to be used for scheduling all native actions. To this end we are depreciating the `schedule_notify_task` and `schedule_native_transfer_task` extrinsics. These extrinsics will be removed from the runtime in early January 2023. 

## Dynamic Dispatch Extrinsic
**Params**
* provided_id: An id provided by the user. This id must be unique for the user.
* execution_times: The list of unix standard times in seconds for when the task should run.
* call: The call that will be dispatched.

**Events**
```		
/// The result of the DynamicDispatch action.
DynamicDispatchResult {
	who: AccountOf<T>,
	task_id: TaskId<T>,
	result: DispatchResult, (Ok(), Err(<error>))
},
/// The call for the DynamicDispatch action can no longer be decoded.
CallCannotBeDecoded {
	who: AccountOf<T>,
	task_id: TaskId<T>,
}
```


# Migration Information

## schedule_notify_task
This extrinsic allows a user to schedule an on-chain event. The equivalent for this is using `System.Remark_with_event` call with Dynamic Dispatch.

**Event Mapping**
* Notify -> Remarked

```
/// On on-chain remark happened.
Remarked { 
	sender: T::AccountId,
	hash: T::Hash
}
```

## schedule_native_transfer_task
This extrinsic allows a user to schedule a transfer of the OAK native token. The equivalent for this is using `Balances.Transfer` call with Dynamic Dispatch.

**Event Mapping**
* SuccessfullyTransferredFunds -> DynamicDispatchResult (if the result is OK) OR Transfer
* TransferFailed -> DynamicDispatchResult (if the result is Err)

```
/// Transfer succeeded.
Transfer {
	from: T::AccountId,
	to: T::AccountId,
	amount: T::Balance
}
```

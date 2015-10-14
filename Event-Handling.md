CQP applet needs to define event handlers in `<appid>.json` and export correct functions so that your applet will be noticed when event occurs.

## Part `<appid>.json`

```javascript

{
	// Irrelative parts are hidden.
	"event": [
		{
			// The id and the type should be defined by CQP.
			"id": 1,
			"type": 21,
			"name": "PrivateMessageHandler", // The event handler name showed in settings.
			"function": "PrivateMessageHandler", // The event handler function name exported.
			"priority": 30000 // The priority, the bigger the higher. Only x0000 are supported.
		},
		{
			"id": 2,
			"type": 2,
			"name": "GroupMessageHandler",
			"function": "GroupMessageHandler",
			"priority": 20000
		}
	]
}

```

For further information, try reading the `.json` file from official non-Rust SDKs.

## Part `.rs`

You will have to use `pub extern "stdcall"` keywords for the exported functions to work properly.

Besides, CQP requires exact exported function names, so you need to use something like `#[export_name="\x01_AppInfo"]` to achieve this. Read the commented issue URL for more information.

Properly exported `AppInfo` and `Initialize` functions are required for your applets to be loaded successfully.

```rust

// https://github.com/rust-lang/rust/issues/17806

#[export_name="\x01_AppInfo"]
pub extern "stdcall" fn app_info() -> *const i8 {
	
	// You must return CQAPI_VERSION + ',' + YOUR_APPID.
	return gbk!("9,com.github.res.pupurium_r");

}

#[export_name="\x01_Initialize"]
pub extern "stdcall" fn initialize(AuthCode: i32) -> i32 {

	// You should save the AuthCode somewhere else as it's required in every CQ_ function.

	return cqpapi::EVENT_IGNORE;

}

#[export_name="\x01_PrivateMessageHandler"]
pub extern "stdcall" fn private_message_handler(subType: i32, sendTime: i32, qqNum: i64, msg: *const i8, font: i32) -> i32 {
	
	return cqpapi::EVENT_IGNORE;

}

#[export_name="\x01_GroupMessageHandler"]
pub extern "stdcall" fn group_message_handler(subType: i32, sendTime: i32, groupNum: i64, qqNum: i64, anonymousName: *const i8, msg: *const i8, font: i32) -> i32 {
	
	return cqpapi::EVENT_IGNORE;

}

```
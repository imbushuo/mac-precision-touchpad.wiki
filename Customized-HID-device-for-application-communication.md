This driver exposes three HID devices, including one customized HID device for application communication. It is intended to adjust sensitivity on-the-fly. Setting will not persist in registry at this moment (but will enable later).

This device exposes the following HID top-level collection.

	#define AAPL_PTP_USERMODE_CONFIGURATION_APP_TLC \
		USAGE_PAGE_1, 0x00, 0xff, /* Usage Page: Vendor defined */ \
		USAGE, 0x01, /* Usage: Vendor Usage 0x01 */ \
		BEGIN_COLLECTION, 0x01, /* Begin Collection: Application */ \
			REPORT_ID, REPORTID_UMAPP_CONF, /* Report ID: User-mode Application configuration */ \
			USAGE, 0x01, /* Usage: Vendor Usage 0x01 */ \
			LOGICAL_MINIMUM, 0x00, /* Logical Minimum 0 */ \
			LOGICAL_MAXIMUM_2, 0xff, 0x00, /* Logical Maximum 255 */ \
			REPORT_SIZE, 0x08, /* Report Size: 8 */ \
			REPORT_COUNT, 0x03, /* Report Count: 3 */ \
			FEATURE, 0x02, /* Feature: (Data, Var, Abs) */ \
		END_COLLECTION

Please refer to driver routine (in `Hid.c`) to see how it works. We are changing the finger detection technology, so this top level collection is subject to change.
<template>
	<v-card
		class="cards mb-0 mt-3 py-2 px-3 rounded-lg resizable pos-themed-card"
		style="resize: vertical; overflow: auto"
	>
		<v-row dense>
			<!-- Summary Info -->
			<v-col cols="12" md="7">
				<v-row dense>
					<!-- Total Qty -->
					<v-col cols="6">
						<v-text-field
							:model-value="formatFloat(total_qty, hide_qty_decimals ? 0 : undefined)"
							:label="frappe._('Total Qty')"
							prepend-inner-icon="mdi-format-list-numbered"
							variant="solo"
							density="compact"
							readonly
							color="accent"
						/>
					</v-col>

					<!-- Additional Discount -->
					<v-col cols="6" v-if="!pos_profile.posa_use_percentage_discount">
						<v-text-field
							ref="additionalDiscountField"
							v-model="additionalDiscountDisplay"
							@update:model-value="handleAdditionalDiscountUpdate"
							@focus="handleAdditionalDiscountFocus"
							@blur="handleAdditionalDiscountBlur"
							:label="frappe._('Additional Discount')"
							prepend-inner-icon="mdi-cash-minus"
							variant="solo"
							density="compact"
							color="warning"
							:prefix="currencySymbol(pos_profile.currency)"
							:disabled="
								!pos_profile.posa_allow_user_to_edit_additional_discount ||
								!!discount_percentage_offer_name
							"
							class="summary-field"
						/>
					</v-col>

					<!-- Additional Discount Percentage -->
					<v-col cols="6" v-else>
						<v-text-field
							ref="additionalDiscountField"
							v-model="additionalDiscountPercentageDisplay"
							@update:model-value="handleAdditionalDiscountPercentageUpdate"
							@change="$emit('update_discount_umount')"
							@focus="handleAdditionalDiscountPercentageFocus"
							@blur="handleAdditionalDiscountPercentageBlur"
							:rules="[isNumber]"
							:label="frappe._('Additional Discount %')"
							suffix="%"
							prepend-inner-icon="mdi-percent"
							variant="solo"
							density="compact"
							color="warning"
							:disabled="
								!pos_profile.posa_allow_user_to_edit_additional_discount ||
								!!discount_percentage_offer_name
							"
							class="summary-field"
						/>
					</v-col>

					<!-- Items Discount -->
					<v-col cols="6">
						<v-text-field
							:model-value="formatCurrency(total_items_discount_amount)"
							:prefix="currencySymbol(displayCurrency)"
							:label="frappe._('Items Discounts')"
							prepend-inner-icon="mdi-tag-minus"
							variant="solo"
							density="compact"
							color="warning"
							readonly
							class="summary-field"
						/>
					</v-col>

					<!-- Total -->
					<v-col cols="6">
						<v-text-field
							:model-value="formatCurrency(subtotal)"
							:prefix="currencySymbol(displayCurrency)"
							:label="frappe._('Total')"
							prepend-inner-icon="mdi-cash"
							variant="solo"
							density="compact"
							readonly
							color="success"
							class="summary-field"
						/>
					</v-col>

					<!-- Sales Person -->
					<v-col cols="12">
						<v-select
							density="compact"
							clearable
							variant="solo"
							color="success"
							class="summary-field"
							prepend-inner-icon="mdi-account"
							:label="frappe._('Sales Person')"
							v-model="sales_person"
							:items="sales_persons"
							item-title="title"
							item-value="value"
							:no-data-text="__('Sales Person not found')"
							hide-details
							:disabled="readonly"
						/>
					</v-col>
				</v-row>
			</v-col>

			<!-- Action Buttons -->
			<v-col cols="12" md="5">
				<v-row dense>
					<v-col cols="6">
						<v-btn
							block
							color="accent"
							theme="dark"
							prepend-icon="mdi-content-save"
							@click="handleSaveAndClear"
							class="summary-btn"
							:loading="saveLoading"
							:disabled="actionBusy && !saveLoading"
						>
							{{ __("Save & Clear") }}
						</v-btn>
					</v-col>

					<v-col cols="6">
						<v-btn
							block
							color="warning"
							theme="dark"
							prepend-icon="mdi-file-document"
							@click="handleLoadDrafts"
							class="white-text-btn summary-btn"
							:loading="loadDraftsLoading"
							:disabled="actionBusy && !loadDraftsLoading"
						>
							{{ __("Load Drafts") }}
						</v-btn>
					</v-col>

					<v-col cols="6" v-if="pos_profile.custom_allow_select_sales_order == 1">
						<v-btn
							block
							color="info"
							theme="dark"
							prepend-icon="mdi-book-search"
							@click="handleSelectOrder"
							class="summary-btn"
							:loading="selectOrderLoading"
							:disabled="actionBusy && !selectOrderLoading"
						>
							{{ __("Select S.O") }}
						</v-btn>
					</v-col>

					<v-col cols="6">
						<v-btn
							block
							color="error"
							theme="dark"
							prepend-icon="mdi-close-circle"
							@click="handleCancelSale"
							class="summary-btn"
							:loading="cancelLoading"
							:disabled="actionBusy && !cancelLoading"
						>
							{{ __("Cancel Sale") }}
						</v-btn>
					</v-col>

					<v-col cols="6" v-if="pos_profile.posa_allow_return == 1">
						<v-btn
							block
							color="secondary"
							theme="dark"
							prepend-icon="mdi-backup-restore"
							@click="handleOpenReturns"
							class="summary-btn"
							:loading="returnsLoading"
							:disabled="actionBusy && !returnsLoading"
						>
							{{ __("Sales Return") }}
						</v-btn>
					</v-col>

					<v-col cols="6" v-if="pos_profile.posa_allow_print_draft_invoices">
						<v-btn
							block
							color="primary"
							theme="dark"
							prepend-icon="mdi-printer"
							@click="handlePrintDraft"
							class="summary-btn"
							:loading="printLoading"
							:disabled="actionBusy && !printLoading"
						>
							{{ __("Print Draft") }}
						</v-btn>
					</v-col>

					<v-col cols="6">
						<v-btn
							block
							color="info"
							theme="dark"
							prepend-icon="mdi-tag"
							@click="handleApplyOffers"
							class="summary-btn"
							:loading="applyOffersLoading"
							:disabled="actionBusy && !applyOffersLoading"
						>
							{{ __("Apply Offers") }}
						</v-btn>
					</v-col>

					<v-col cols="12" v-if="can_collect_payment">
						<v-btn
							block
							color="success"
							theme="dark"
							size="large"
							prepend-icon="mdi-credit-card"
							@click="handleShowPayment"
							class="summary-btn pay-btn"
							:loading="paymentLoading"
							:disabled="actionBusy && !paymentLoading"
						>
							{{ __("PAY") }}
						</v-btn>
					</v-col>
				</v-row>
			</v-col>
		</v-row>
	</v-card>
</template>

<script>
export default {
	props: {
		pos_profile: Object,
		total_qty: [Number, String],
		additional_discount: Number,
		additional_discount_percentage: Number,
		total_items_discount_amount: Number,
		subtotal: Number,
		displayCurrency: String,
		formatFloat: Function,
		formatCurrency: Function,
		currencySymbol: Function,
		discount_percentage_offer_name: [String, Number],
		isNumber: Function,
		// Action handlers. Declared as props (not emits) so the parent's
		// @save-and-clear="..." listeners arrive as functions whose promises
		// we can await - $emit() returns nothing, so it cannot be awaited.
		onSaveAndClear: Function,
		onLoadDrafts: Function,
		onSelectOrder: Function,
		onCancelSale: Function,
		onOpenReturns: Function,
		onPrintDraft: Function,
		onApplyOffers: Function,
		onShowPayment: Function,
	},

	data() {
		return {
			// Loading states
			saveLoading: false,
			loadDraftsLoading: false,
			selectOrderLoading: false,
			cancelLoading: false,
			returnsLoading: false,
			printLoading: false,
			applyOffersLoading: false,
			paymentLoading: false,
			// True while any action button is running; blocks repeat clicks
			actionBusy: false,


			payment_collection_role: null,
			can_collect_payment: false,
			// Discount states
			additionalDiscountDisplay: null,
			additionalDiscountPercentageDisplay: null,
			isEditingAdditionalDiscount: false,
			isEditingAdditionalDiscountPercentage: false,

			// Sales Person
			sales_persons: [],
			sales_person: "",
			selected_sales_person: null,
		};
	},

	emits: [
		"update:additional_discount",
		"update:additional_discount_percentage",
		"update_discount_umount",

		// Send Sales Persons to parent
		"sales-persons-loaded",
		"sales-person-selected",
	],

	computed: {
		hide_qty_decimals() {
			try {
				const saved = localStorage.getItem("posawesome_item_selector_settings");

				if (saved) {
					const opts = JSON.parse(saved);
					return !!opts.hide_qty_decimals;
				}
			} catch (e) {
				console.error("Failed to load item selector settings:", e);
			}

			return false;
		},

	},

	watch: {
		additional_discount(value) {
			if (!this.isEditingAdditionalDiscount) {
				this.additionalDiscountDisplay = this.normalizeDiscountDisplay(value);
			}
		},

		additional_discount_percentage(value) {
			if (!this.isEditingAdditionalDiscountPercentage) {
				this.additionalDiscountPercentageDisplay =
					this.normalizeDiscountDisplay(value);
			}
		},
		sales_person(value) {
			this.$nextTick(() => {
				this.$emit("sales-person-selected", value || null);
			});
		},
	},

	created() {
		this.additionalDiscountDisplay =
			this.normalizeDiscountDisplay(this.additional_discount);

		this.additionalDiscountPercentageDisplay =
			this.normalizeDiscountDisplay(this.additional_discount_percentage);
	},

	methods: {
		normalizeDiscountDisplay(value) {
			if (value === 0 || value === "0") {
				return "";
			}

			return value;
		},

		handleAdditionalDiscountUpdate(value) {
			this.$emit("update:additional_discount", value);
		},

		handleAdditionalDiscountFocus() {
			this.isEditingAdditionalDiscount = true;
		},

		handleAdditionalDiscountBlur() {
			this.isEditingAdditionalDiscount = false;
		},

		focusAdditionalDiscountField() {
			const field = this.$refs.additionalDiscountField;
			const input = field?.$el?.querySelector?.("input");

			if (input?.disabled) {
				return;
			}

			input?.focus?.();
		},

		handleAdditionalDiscountPercentageUpdate(value) {
			this.$emit("update:additional_discount_percentage", value);
		},

		handleAdditionalDiscountPercentageFocus() {
			this.isEditingAdditionalDiscountPercentage = true;
		},

		handleAdditionalDiscountPercentageBlur() {
			this.isEditingAdditionalDiscountPercentage = false;
		},

		// Run one action at a time: ignore clicks while an action is still
		// in progress and keep the button loading until its handler settles.
		async runAction(loadingKey, handler) {
			if (this.actionBusy) {
				return;
			}
			this.actionBusy = true;
			this[loadingKey] = true;
			try {
				await handler?.();
			} finally {
				this[loadingKey] = false;
				this.actionBusy = false;
			}
		},

		handleSaveAndClear() {
			return this.runAction("saveLoading", this.onSaveAndClear);
		},

		handleLoadDrafts() {
			return this.runAction("loadDraftsLoading", this.onLoadDrafts);
		},

		handleSelectOrder() {
			return this.runAction("selectOrderLoading", this.onSelectOrder);
		},

		handleCancelSale() {
			return this.runAction("cancelLoading", this.onCancelSale);
		},

		handleOpenReturns() {
			return this.runAction("returnsLoading", this.onOpenReturns);
		},

		handlePrintDraft() {
			return this.runAction("printLoading", this.onPrintDraft);
		},

		handleApplyOffers() {
			return this.runAction("applyOffersLoading", this.onApplyOffers);
		},

		handleShowPayment() {
			return this.runAction("paymentLoading", this.onShowPayment);
		},


		async get_payment_collection_role() {
			try {			

				const company = frappe.defaults.get_user_default("company")
					

				console.log("Company from POS Profile:", company);

				if (!company) {
					console.error("Company not found in POS Profile");
					this.payment_collection_role = null;
					this.can_collect_payment = false;
					return;
				}

				// Now fetch the payment collection role directly from Company
				const companyResponse = await frappe.db.get_value(
					"Company",
					company,
					"custom_role_for_payment_collection_for_pos"
				);

				const requiredRole =
					companyResponse?.message
						?.custom_role_for_payment_collection_for_pos;

				console.log("Required Payment Role:", requiredRole);
				console.log("Current User Roles:", frappe.user_roles);

				this.payment_collection_role = requiredRole || null;

				if (!requiredRole) {
					this.can_collect_payment = false;
					return;
				}

				// Check whether current user has the configured role
				this.can_collect_payment = (frappe.user_roles || []).some(
					(role) =>
						String(role).trim().toLowerCase() ===
						String(requiredRole).trim().toLowerCase()
				);

				console.log(
					"Can Collect Payment:",
					this.can_collect_payment
				);

			} catch (error) {
				console.error(
					"Failed to get payment collection permission:",
					error
				);

				this.payment_collection_role = null;
				this.can_collect_payment = false;
			}
		},
		/**
		 * Fetch Sales Persons once and make the list
		 * available to the parent/other component.
		 */
		get_sales_person_names() {
			console.log("Sap loading started")
			const vm = this;

			// First use local storage if available
			if (
				vm.pos_profile?.posa_local_storage &&
				typeof getSalesPersonsStorage === "function"
			) {
				try {
					const storedSalesPersons = getSalesPersonsStorage();

					if (
						Array.isArray(storedSalesPersons) &&
						storedSalesPersons.length
					) {
						vm.sales_persons = storedSalesPersons;

						// Send the list to the parent
						vm.$emit(
							"sales-persons-loaded",
							vm.sales_persons
						);
					}
				} catch (e) {
					console.error(
						"Failed to load Sales Persons from local storage:",
						e
					);
				}
			}

			// Fetch the latest list from the server
			frappe.call({
				method:
					"posawesome.posawesome.api.utilities.get_sales_person_names",

				callback: function (r) {
					if (r.message && r.message.length > 0) {
						vm.sales_persons = r.message.map((sp) => ({
							value: sp.name,
							title: sp.sales_person_name,
							sales_person_name: sp.sales_person_name,
							name: sp.name,
						}));

						// Update local storage
						if (
							vm.pos_profile?.posa_local_storage &&
							typeof setSalesPersonsStorage === "function"
						) {
							setSalesPersonsStorage(vm.sales_persons);
						}

						// Send Sales Persons to parent/second component
						vm.$emit(
							"sales-persons-loaded",
							vm.sales_persons
						);
					} else {
						vm.sales_persons = [];

						vm.$emit(
							"sales-persons-loaded",
							[]
						);
					}
				},

				error: function (err) {
					console.error(
						"Failed to fetch Sales Persons:",
						err
					);

					// Keep local-storage data if available.
					// Otherwise send an empty list.
					vm.$emit(
						"sales-persons-loaded",
						vm.sales_persons || []
					);
				},
			});
		},
	},

	mounted() {

		// Load Sales Persons when this component is mounted
		this.get_sales_person_names();
		this.get_payment_collection_role();
	},
};
</script>

<style scoped>
.cards {
	background-color: var(--pos-card-bg) !important;
	transition: all 0.3s ease;
}

.white-text-btn {
	color: var(--pos-text-primary) !important;
}

.white-text-btn :deep(.v-btn__content) {
	color: var(--pos-text-primary) !important;
}

.summary-btn {
	transition: all 0.2s ease !important;
	position: relative;
	overflow: hidden;
}

.summary-btn :deep(.v-btn__content) {
	white-space: normal !important;
	transition: all 0.2s ease;
}

.summary-btn:hover {
	transform: translateY(-1px);
	box-shadow: 0 4px 8px rgba(0, 0, 0, 0.15) !important;
}

.summary-btn:active {
	transform: translateY(0);
}

.pay-btn {
	font-weight: 600 !important;
	font-size: 1.1rem !important;
	background: linear-gradient(135deg, #4caf50, #45a049) !important;
	box-shadow: 0 4px 12px rgba(76, 175, 80, 0.3) !important;
}

.pay-btn:hover {
	background: linear-gradient(135deg, #45a049, #3d8b40) !important;
	box-shadow: 0 6px 16px rgba(76, 175, 80, 0.4) !important;
	transform: translateY(-2px);
}

.summary-field {
	transition: all 0.2s ease;
}

.summary-field:hover {
	transform: translateY(-1px);
	box-shadow: 0 2px 4px rgba(0, 0, 0, 0.1);
}

@media (max-width: 768px) {
	.summary-btn {
		font-size: 0.875rem !important;
		padding: 8px 12px !important;
	}

	.pay-btn {
		font-size: 1rem !important;
	}

	.summary-field {
		font-size: 0.875rem;
	}
}

@media (max-width: 480px) {
	.summary-btn {
		font-size: 0.8rem !important;
		padding: 6px 8px !important;
	}

	.pay-btn {
		font-size: 0.95rem !important;
	}
}

.summary-btn:deep(.v-btn__loader) {
	opacity: 0.8;
}

:deep([data-theme="dark"]) .summary-btn,
:deep(.v-theme--dark) .summary-btn {
	box-shadow: 0 2px 8px rgba(0, 0, 0, 0.3) !important;
}

:deep([data-theme="dark"]) .summary-btn:hover,
:deep(.v-theme--dark) .summary-btn:hover {
	box-shadow: 0 4px 12px rgba(0, 0, 0, 0.4) !important;
}
</style>

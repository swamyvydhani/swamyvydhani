import { LightningElement, api, track, wire } from 'lwc';  

//import {showSuccessToast, showErrorToast} from "c/aib_utilComponent";

//import statements for Custom Labels
import marginLabel from '@salesforce/label/c.AIB_Margin';
import amountLabel from '@salesforce/label/c.AIB_Amount';
import monthlyLabel from '@salesforce/label/c.AIB_QC_Monthly';
import newQuoteLabel from '@salesforce/label/c.AIB_SMENewQuote';//CT-31688
import periodLabel from '@salesforce/label/c.AIB_QC_PeriodLabel';
import termMonthsLabel from '@salesforce/label/c.AIB_TermMonths';
import annuityCILabel from '@salesforce/label/c.AIB_QC_AnnuityCI';
import rateTypeFixedLabel from '@salesforce/label/c.AIB_QC_Fixed'; //CT-24021
import etpNewMoneyLabel from '@salesforce/label/c.AIB_ETPNewMoney';
import rateTypeLabel from '@salesforce/label/c.AIB_QC_RateTypeLabel';
import seasonalLabel from '@salesforce/label/c.AIB_QC_SeasonalLabel';
import termErrorLabel from '@salesforce/label/c.AIB_QC_TermErrorValue';
import rateTypeVariableLabel from '@salesforce/label/c.AIB_QC_Variable'; //CT-24021
import termHelpTextLabel from '@salesforce/label/c.AIB_QC_TermHelpText';
import deferredAnnuity from '@salesforce/label/c.AIB_QC_DeferredAnnuity'; 
import marginAdjustmentLabel from '@salesforce/label/c.AIB_MarginAdjustment';
import periodMonthsLabel from '@salesforce/label/c.AIB_QC_Period_Months_Label';
import repaymentTypeLabel from '@salesforce/label/c.AIB_QC_RepaymentTypeLabel';
import repaymentStructureLabel from '@salesforce/label/c.AIB_RepaymentStructure';
import interestOnlyAnnuity from '@salesforce/label/c.AIB_QC_InterestOnlyAnnuity';
import seasonalMonthsLabel from '@salesforce/label/c.AIB_QC_SeasonalMonthsLabel';
import termMinLengthErrorLabel from '@salesforce/label/c.AIB_QC_TermMinimumError';
import termMaxLengthErrorLabel from '@salesforce/label/c.AIB_QC_TermMaximumError'; //CT-25943,25942
import maxPeriodMonthsError from '@salesforce/label/c.AIB_QC_MaxPeriodMonthsError';
import etpNewMoneyInfoUrlLabel from '@salesforce/label/c.AIB_QC_ETPNewMoneyInfoURL';
import repaymentDateErrorLabel from '@salesforce/label/c.AIB_QC_RepaymentDateError';//CT-24302
import valueReqErrorLabel from '@salesforce/label/c.AIB_QC_ErrorWhenValueIsMissing'; 
import sumOfPeriodMonthsError from '@salesforce/label/c.AIB_QC_SumOfPeridMonthsError';
import minSeasonalMonthsError from '@salesforce/label/c.AIB_QC_MinSeasonalMonthsError';
import maxSeasonalMonthsError from '@salesforce/label/c.AIB_QC_MaxSeasonalMonthsError';
import repaymentFrequencyLabel from '@salesforce/label/c.AIB_QC_RepaymentFrequencyLabel';
import firstRepaymentDateLabel from '@salesforce/label/c.AIB_QC_FirstRepaymentDateLabel';
import arrangementFeePercentLabel from '@salesforce/label/c.AIB_ArrangementFeePercentLabel';
import rateTypeAndAmountErrorLabel from '@salesforce/label/c.AIB_QC_RateTypeAndAmountError';//CT-25943,25942
import periodMonthsMinLengthError from '@salesforce/label/c.AIB_QC_PeriodMonthsMinimumError';
import seasonalRepaymentDateErrorLabel from '@salesforce/label/c.AIB_QC_SeasonalRepaymentDateError';//CT-24302
import notApplicableSeasonalMonthsLabel from '@salesforce/label/c.AIB_QC_NotApplicableSeasonalMonths';
import etpNewMoneyValidationErrorLabel from '@salesforce/label/c.AIB_QC_SMEEtpNewMoneyValidationErrorLabel';//CT-26160
import newMoneyFieldLabel from '@salesforce/label/c.AIB_QC_SMENewMoneyFieldLabel';//CTD-829
import etpNewMoneyBlankValidationErrorLabel from '@salesforce/label/c.AIB_QC_SMEEtpNewMoneyBlankValidationErrorLabel'; //SME1-3023
import hideFixedRateLabel from '@salesforce/label/c.AIB_SME_HideFixedRateLabel'; //SME1-6330
import yesLabel from '@salesforce/label/c.AIB_Yes';
import jurisdictionFTLabel from '@salesforce/label/c.AIB_FTJurisdictionLabel';
import AIB_QuoteVariableRepaymentError from '@salesforce/label/c.AIB_QuoteVariableRepaymentError'; //NCFL-3828
import quoteRepayInterestOnlyBullet from '@salesforce/label/c.AIB_QC_InterestOnlyBullet'; //NCFL-3828
import quoteVariableAmount from '@salesforce/label/c.AIB_QuoteVarPurposeRepayAmount'; //NCFL-3828
import quoteVariableTerm from '@salesforce/label/c.AIB_QuoteVarPurposeRepayTerm'; //NCFL-3828
import ROIJurisdictionLabel from '@salesforce/label/c.AIB_JurisdictionROI'; //NCFL-3828
import greenLabel from '@salesforce/label/c.AIB_SME_QC_GreenLabel'; //Green POC
import transitionLabel from '@salesforce/label/c.AIB_SME_QC_TransitionLabel'; //Green POC
import standardLabel from '@salesforce/label/c.AIB_SME_QC_StandardLabel'; //Green POC

//import statement for Standard API
import { getObjectInfo, getPicklistValues } from 'lightning/uiObjectInfoApi';

//import statement for Objects API
import QUOTE_OBJECT from '@salesforce/schema/AIB_Quote__c';
import RATE_TYPE from '@salesforce/schema/AIB_Quote__c.AIB_RateType__c';
import REPAYMENT_STRUCTURE from '@salesforce/schema/AIB_Quote__c.AIB_RepaymentStructure__c';

export default class Aib_qc_smeTermLoanQuoteComponent extends LightningElement{
    
    //used to assing value to individual variable
    @track minFRD; //CT-24302
    @track maxFRD; //CT-24302
    @track frdError; //CT-24302 
    @track minAmount; //CT-25943,25942
    @track maxAmount; //CT-25943,25942
    @track existingRateType;
    @track existingAmount;
    @track existingRepaymentFrequency;//CT-31153
    @track existingTermMonths; //CT-31153
    @track existingPeriodMonths; //CT-31153
    @track existingSeasonalMonths = []; //CT-31153
    @track termHelpText = '';
    @track repaymentFrequency;
    @track repaymentStructure;
    @track existingRepaymentStructure; //CT-27367
    @track seasonalMonthsErrorMsg = ''; //CT-24020
    @track noOfseasonalMonthsSelected = 0; //CT-24020
    @track isMinFRDpresent = false; //CT-24302
    @track isMinMaxFRDpresent = true; //CT-24302
    @track isPeriodMonthsDisable = true;    
    @track isMinMaxFRDNotPresent = false; //CT-24302
    @track isSeasonalMonthsInvalid = true; //CT-24020
    @track isRepaymentStructureSelected = false;    
    @track isSeasonalMonthsSelectionOnloadDone = false;
   
    //@api termloanquoteinput = {};
    //alternative to @api field using getter and setter 
    _termloanquoteinput;
    _etpNewMoneyValueMissingErrorLabel;

    //drop down options fields
    @track rateTypeOptions;
    @track repaymentStructureOptions;

    @track arrangeFeeCurrencyLabel;
    
    //used as wrapper variable
    @track smeTermLoanQuoteWrapper;
    @track smeRepaymentList = []; 
    @track seasonalMonthsList = ['Jan', 'Feb', 'Mar', 'Apr', 'May', 'June', 'July', 'Aug', 'Sept', 'Oct', 'Nov', 'Dec']; //CT-24303
    @track monthMap = new Map([["Jan", 1], ["Feb", 2], ["Mar", 3], ["Apr", 4], ["May", 5], ["June", 6], ["July", 7], ["Aug", 8], ["Sept", 9], ["Oct", 10], ["Nov", 11], ["Dec", 12]]);
    @track isROIJurisdiction;

    
    repaymentFrequencyMap = new Map();
    repaymentStructureFrequencyMap = new Map();

    repaymentFrequencyOptions = [];
    
    selectedMonths = new Set();
    greenTransitionLabelsSet = new Set([greenLabel,transitionLabel]); //Green POC

    //create required field error message by re-using valueReqErrorLabel and append field custom labels 
    rateTypeErrorLabel = valueReqErrorLabel + " '"+ rateTypeLabel + "'";
    amountFieldErrorLabel = valueReqErrorLabel+ " '"+ amountLabel + "'";
    termMonthsErrorLabel = valueReqErrorLabel + " '"+ termMonthsLabel + "'";
    etpNewMoneyErrorLabel = valueReqErrorLabel + " '"+ etpNewMoneyLabel + "'";
    periodMonthsErrorLabel = valueReqErrorLabel + " '"+ periodMonthsLabel + "'"; 
    firstRepaymentDateErrorLabel = valueReqErrorLabel + " '"+ firstRepaymentDateLabel+ "'"; //CT-24303
    repaymentFrequencyErrorLabel = valueReqErrorLabel + " '"+ repaymentFrequencyLabel + "'"; 
    newMoneyErrorLabel = valueReqErrorLabel + " '"+ newMoneyFieldLabel+ "'";//CTD-829
    

    label = {
        yesLabel,
        standardLabel,//Green POC
        amountLabel,
        marginLabel,
        periodLabel,
        monthlyLabel,
        newQuoteLabel, //CT-31688
        seasonalLabel,
        rateTypeLabel,
        annuityCILabel,
        termErrorLabel,
        termMonthsLabel,
        deferredAnnuity,
        etpNewMoneyLabel,
        newMoneyFieldLabel,//CTD-829
        hideFixedRateLabel, //SME1-6330
        periodMonthsLabel,
        termHelpTextLabel,
        rateTypeFixedLabel, //CT-24021
        repaymentTypeLabel,
        interestOnlyAnnuity,
        jurisdictionFTLabel,
        seasonalMonthsLabel,
        maxPeriodMonthsError,
        marginAdjustmentLabel,
        rateTypeVariableLabel, //CT-24021
        minSeasonalMonthsError,        
        maxSeasonalMonthsError,
        sumOfPeriodMonthsError, 
        repaymentFrequencyLabel,
        termMinLengthErrorLabel,
        termMaxLengthErrorLabel,//CT-25943,25942
        etpNewMoneyInfoUrlLabel,
        repaymentStructureLabel,        
        firstRepaymentDateLabel,
        repaymentDateErrorLabel,
        periodMonthsMinLengthError,
        arrangementFeePercentLabel,
        rateTypeAndAmountErrorLabel,//CT-25943,25942
        seasonalRepaymentDateErrorLabel,
        notApplicableSeasonalMonthsLabel,
        etpNewMoneyValidationErrorLabel, //CT-26160
        etpNewMoneyBlankValidationErrorLabel, //SME1-3023
        AIB_QuoteVariableRepaymentError, //NCFL-3828
        quoteRepayInterestOnlyBullet, //NCFL-3828
        quoteVariableAmount, //NCFL-3828
        quoteVariableTerm, //NCFL-3828
        ROIJurisdictionLabel //NCFL-3828
    };

    @api
    set termloanquoteinput(value){
        if(this._termloanquoteinput !== value){
            this._termloanquoteinput = value;
            this.smeTermLoanQuoteWrapper = JSON.parse(JSON.stringify(value));
        }
    }

    get termloanquoteinput(){
        return this._termloanquoteinput;
    }
    
    @api
    get etpNewMoneyFieldErrorValueLabel(){
        
        if(this.isROIJurisdiction){            
            return this.etpNewMoneyErrorLabel;
        }
        else{
            return this.newMoneyErrorLabel;
        }
    }

    @wire(getObjectInfo, { 
        objectApiName: QUOTE_OBJECT 
    })  quoteMetadata;

    @wire(getPicklistValues, {
        recordTypeId: '$quoteMetadata.data.defaultRecordTypeId',
        fieldApiName: REPAYMENT_STRUCTURE
    })
    wiredRepaymentStructurePicklistValues({error, data}){
        if (error) {
            console.log(error);
        }else{
            // reset values to handle eg data provisioned then error provisioned
            this.repaymentStructureOptions = undefined;
            if (data) {
                this.repaymentStructureOptions = data.values;
                this.generateRepaymentFrequencyOptions();
                this.generateRepaymentTypeList();
            }
        } 
    }

    @wire(getPicklistValues, {
        recordTypeId: '$quoteMetadata.data.defaultRecordTypeId',
        fieldApiName: RATE_TYPE
    })
    wiredRateTypePicklistValues({error, data}){
        if (error) {
            console.log(error);
        }else{
            // reset values to handle eg data provisioned then error provisioned
            this.rateTypeOptions = undefined;
            if (data) {
                //SME1-6330
                if(this.smeTermLoanQuoteWrapper){
                    if(this.smeTermLoanQuoteWrapper.quoteInput.userJurisdiction == this.label.jurisdictionFTLabel && this.label.hideFixedRateLabel == this.label.yesLabel){
                       let niVariableOptions = data.values.filter(opt => opt.value == this.label.rateTypeVariableLabel);
                        this.rateTypeOptions = niVariableOptions;
                    }else{
                        this.rateTypeOptions = data.values;
                    }
                }
            }
        } 
    }
    //CT-25943,CT-25942
    generateRepaymentFrequencyOptions(){
        this.repaymentStructureFrequencyMap = new Map();        
        this.repaymentFrequencyMap = new Map();     
        this.smeTermLoanQuoteWrapper.quoteInput.repaymentFrequencyList.forEach(repaymentFreq => {
            let repaymentFreqDropdownOptions = [];
            if(this.repaymentStructureFrequencyMap.has(repaymentFreq.AIB_RepaymentStructure__r.AIB_Label__c)){
                repaymentFreqDropdownOptions = this.repaymentStructureFrequencyMap.get(repaymentFreq.AIB_RepaymentStructure__r.AIB_Label__c);
                let hasValue = repaymentFreqDropdownOptions.some(option => option['label'] === repaymentFreq.MasterLabel);
                if(!hasValue){
                    repaymentFreqDropdownOptions.push({label : repaymentFreq.MasterLabel , value: repaymentFreq.MasterLabel}); 
                }
            }
            else{
                repaymentFreqDropdownOptions.push({label: repaymentFreq.MasterLabel, value: repaymentFreq.MasterLabel}); 
            }
            this.repaymentStructureFrequencyMap.set(repaymentFreq.AIB_RepaymentStructure__r.AIB_Label__c, repaymentFreqDropdownOptions);
            
            //Creating map of RepaymentFrequency and its related metadata
            let repaymentFreqList = [];
            if(this.repaymentFrequencyMap.has(repaymentFreq.AIB_RepaymentStructure__r.AIB_Label__c  + ':' +
                                                repaymentFreq.MasterLabel + ':' + 
                                                repaymentFreq.AIB_SMEAmountValidation__r.AIB_RateType__c  + ':' + repaymentFreq.AIB_SME_PropositionType__c)){
                repaymentFreqList = this.repaymentFrequencyMap.get(repaymentFreq.AIB_RepaymentStructure__r.AIB_Label__c  + ':' +
                                                                    repaymentFreq.MasterLabel + ':' + 
                                                                    repaymentFreq.AIB_SMEAmountValidation__r.AIB_RateType__c  + ':' + repaymentFreq.AIB_SME_PropositionType__c);
                repaymentFreqList.push(repaymentFreq);                                    
            }else{
                repaymentFreqList.push(repaymentFreq);
            }
            this.repaymentFrequencyMap.set(repaymentFreq.AIB_RepaymentStructure__r.AIB_Label__c  + ':' +
                                                repaymentFreq.MasterLabel + ':' + 
                                                repaymentFreq.AIB_SMEAmountValidation__r.AIB_RateType__c  + ':' + repaymentFreq.AIB_SME_PropositionType__c, repaymentFreqList);

        });

        this.evaluateExistingQuote();
        this.repaymentFrequencyOptions = this.repaymentStructureFrequencyMap.get(this.smeTermLoanQuoteWrapper.quoteInput.repaymentStructure); 
        this.setMinMaxAmount(); //CT-24021
    }

    generateRepaymentTypeList(){
        this.repaymentTypeMap = new Map();
        this.smeTermLoanQuoteWrapper.quoteInput.repaymentTypeList.forEach(repaymentType => {
            let repaymentList = [];
            if(this.repaymentTypeMap.has(repaymentType.AIB_RepaymentStructure__r.AIB_Label__c)){
                repaymentList = this.repaymentTypeMap.get(repaymentType.AIB_RepaymentStructure__r.AIB_Label__c);
                repaymentList.push(repaymentType); 
            }
            else{
                repaymentList.push(repaymentType); 
            }
            
            this.repaymentTypeMap.set(repaymentType.AIB_RepaymentStructure__r.AIB_Label__c, repaymentList);
            this.isRepaymentStructureSelected = true;
            this.smeRepaymentList = this.repaymentTypeMap.get(this.smeTermLoanQuoteWrapper.quoteInput.repaymentStructure);
            //CT-31168(Moved from generateRepaymentFrequencyOptions to this method to get the deferred periodmonths)
            if(this.smeTermLoanQuoteWrapper.quoteId != this.label.newQuoteLabel && this.smeTermLoanQuoteWrapper.quoteInput.repaymentStructure == this.label.deferredAnnuity){
                if(this.smeRepaymentList){
                    let deferred = this.label.deferredAnnuity.split(' ');
                    for(var i = 0; i < this.smeRepaymentList.length; i++){
                        if(deferred.length > 0 && this.smeRepaymentList[i].AIB_PeriodMonthsDataSetId__c.startsWith(deferred[0].toLowerCase()) && !isNaN(parseInt(this.smeRepaymentList[0].AIB_PeriodMonthsValue__c))){
                            this.setMinMaxDateForFRD(parseInt(this.smeRepaymentList[0].AIB_PeriodMonthsValue__c));
                            break; 
                       }             
                    }
                }
            }
            else{
                this.setMinMaxDateForFRD(null); //CT-24302
            } 
        });
    }
    
    renderedCallback(){
        
        //To highlight seasonal months button on load of existing quote
        if(this.smeTermLoanQuoteWrapper.quoteId != this.label.newQuoteLabel && this.smeRepaymentList && this.smeTermLoanQuoteWrapper.quoteInput.repaymentStructure == this.label.seasonalLabel
        && !this.isSeasonalMonthsSelectionOnloadDone){
            let seasonalMonthsSelected = [];            
            for(let i = 0; i < this.smeRepaymentList.length; i++){
                if(this.smeRepaymentList[i].AIB_IsSeasonalRepayment__c && this.smeRepaymentList[i].AIB_SeasonalMonthsValue__c){
                    seasonalMonthsSelected = this.smeRepaymentList[i].AIB_SeasonalMonthsValue__c.split(',');
                }
            }
        
            if(seasonalMonthsSelected.length > 0){
                for(let j = 0; j < seasonalMonthsSelected.length; j++){
                    let seasonalMonthBtn = this.template.querySelector("[data-monthnumber='"+(seasonalMonthsSelected[j]-1)+"']");
                    //checking  if selected month button is already highlighted  
                    if(seasonalMonthBtn.variant != 'brand'){
                        seasonalMonthBtn.variant = 'brand';
                        this.noOfseasonalMonthsSelected++;
                        this.selectedMonths.add(parseInt(seasonalMonthsSelected[j]));
                    }
                }
                this.isSeasonalMonthsSelectionOnloadDone = true;
            }
            this.existingSeasonalMonths = seasonalMonthsSelected;
        }
    }

    evaluateExistingQuote(){
        this.isROIJurisdiction = this.smeTermLoanQuoteWrapper.quoteInput.userJurisdiction == 'ROI' ? true : false; //CTD-829
        if(this.smeTermLoanQuoteWrapper.quoteId == this.label.newQuoteLabel){
            this.smeTermLoanQuoteWrapper.quoteInput.repaymentStructure = this.label.annuityCILabel;
            this.smeTermLoanQuoteWrapper.quoteInput.repaymentFrequency = this.label.monthlyLabel;
            this.smeTermLoanQuoteWrapper.quoteInput.etpNewMoney = undefined; 
        }
        else if(this.smeTermLoanQuoteWrapper.quoteId != this.label.newQuoteLabel){
            this.existingRateType = this.smeTermLoanQuoteWrapper.quoteInput.rateType;
            this.existingRepaymentStructure = this.smeTermLoanQuoteWrapper.quoteInput.repaymentStructure; // CT-27367
            this.existingAmount = this.smeTermLoanQuoteWrapper.quoteInput.amount; // CT-30654
            this.existingTermMonths = this.smeTermLoanQuoteWrapper.quoteInput.termMonths; // CT-31153
            this.existingPeriodMonths = this.smeTermLoanQuoteWrapper.quoteInput.periodMonths; // CT-31153
       //     this.existingSeasonalMonths = this.smeTermLoanQuoteWrapper.quoteInput.seasonalMonths; // CT-31153
            this.existingRepaymentFrequency = this.smeTermLoanQuoteWrapper.quoteInput.repaymentFrequency;//CT-31153
            this.isPeriodMonthsDisable = false;
            if(this.smeTermLoanQuoteWrapper.quoteInput.repaymentStructure == this.label.deferredAnnuity){
                this.isMinMaxFRDpresent = true;
                this.isMinMaxFRDNotPresent = false;
            }
            else if(this.smeTermLoanQuoteWrapper.quoteInput.repaymentStructure == this.label.seasonalLabel){
                this.isMinMaxFRDpresent = false;
                this.isMinMaxFRDNotPresent = false;
                this.isMinFRDpresent = true;                
            }
        }
    }

    handleTermMonthsBlur(event){
        if(this.smeTermLoanQuoteWrapper.quoteInput.termMonths != event.target.value){
            this.handleFieldChange(event);
            this.resetPeriodMonths();
            //CT-24303 //Reset first repayment date if period months are reset for deferred
            if(this.smeTermLoanQuoteWrapper.quoteInput.repaymentStructure == this.label.deferredAnnuity){
                this.resetFirstRepaymentDate(); 
            }
        }
        else{//CT-25943,25942
            //For Scenario to remove field validation on tab out where RateType and Amount are populated after term input
            let isTermMonthsValid = this.validateTermMonths();
            if(isTermMonthsValid && this.smeTermLoanQuoteWrapper.quoteInput.repaymentStructure == this.label.annuityCILabel || this.smeTermLoanQuoteWrapper.quoteInput.repaymentStructure == this.label.seasonalLabel){
                this.evaluatePeriodMonths(this.smeTermLoanQuoteWrapper.quoteInput.termMonths);
            }        
        }
        if(!this.smeTermLoanQuoteWrapper.quoteInput.termMonths){
            this.isPeriodMonthsDisable = true;
        }    
        //CT-25943,25942
        let isAmountValid = this.validateAmount();
        let isRateTypeValid = this.validateRateType(); 
        if(isAmountValid && isRateTypeValid){
            this.setMinMaxDateForFRD(null);
        }
           
    }

    evaluatePeriodMonths(periodValue){
        if(this.smeRepaymentList){
            for(var i = 0; i < this.smeRepaymentList.length; i++){
                    this.smeRepaymentList[i].AIB_PeriodMonthsValue__c = periodValue;
            }
        }
        if(periodValue == null){
            let inputperiodMonthsFields = this.template.querySelectorAll('.periodMonthsClass');
            inputperiodMonthsFields.forEach(inputperiodMonthFields => {
                inputperiodMonthFields.value = null;
                inputperiodMonthFields.setCustomValidity("");
                inputperiodMonthFields.reportValidity();
            });
        }
    }

    handleFieldChange(event){
        this.smeTermLoanQuoteWrapper.quoteInput[event.target.name] = event.target.value; 
    }
    //CT-25943,25942
    validateTermMonths(event){

        let isError = false;
        let errorMessage = '';
        this.termMinError = this.label.termMinLengthErrorLabel;
        let termDivisibility,maximumTerm,minimumTerm;
        let repaymentFrequencyList = this.repaymentFrequencyMap.get(this.smeTermLoanQuoteWrapper.quoteInput.repaymentStructure + ':' + 
        this.smeTermLoanQuoteWrapper.quoteInput.repaymentFrequency + ':' + 
        this.smeTermLoanQuoteWrapper.quoteInput.rateType + ':' + this.smeTermLoanQuoteWrapper.quoteInput.propositionType);
        if(repaymentFrequencyList){
            repaymentFrequencyList.forEach(frequency => {
                if(this.smeTermLoanQuoteWrapper.quoteInput.amount && parseFloat(this.smeTermLoanQuoteWrapper.quoteInput.amount) >= parseFloat(frequency.AIB_SMEAmountValidation__r.AIB_MinimumAmount__c) && 
                parseFloat(this.smeTermLoanQuoteWrapper.quoteInput.amount) <= parseFloat(frequency.AIB_SMEAmountValidation__r.AIB_MaximumAmount__c)){
                    maximumTerm = frequency.AIB_HighestTerm__c;   
                    termDivisibility = frequency.AIB_TermDivisibility__c; 
                    minimumTerm  = frequency.AIB_MinimumTerm__c;
                }
            });
        }
        
        let inputTermLength = this.template.querySelector(".termMonthsClass");
        if((this.smeTermLoanQuoteWrapper.quoteInput.rateType === null || (this.smeTermLoanQuoteWrapper.quoteInput.rateType != null && this.smeTermLoanQuoteWrapper.quoteInput.rateType.length === 0)) 
        ||
        (this.smeTermLoanQuoteWrapper.quoteInput.amount === null || (this.smeTermLoanQuoteWrapper.quoteInput.amount != null && this.smeTermLoanQuoteWrapper.quoteInput.amount.length === 0))){
             isError = true;
             errorMessage = this.label.rateTypeAndAmountErrorLabel;
        } 
        else if(this.smeTermLoanQuoteWrapper.quoteInput.termMonths % 1 != 0){
            isError = true;
            errorMessage = this.label.termErrorLabel;
        }
        //Term cannot be less than 'n' for this frequency (replace n as per above logic based on the frequency selected by user)
        else if(this.smeTermLoanQuoteWrapper.quoteInput.termMonths && minimumTerm && this.smeTermLoanQuoteWrapper.quoteInput.termMonths < minimumTerm ){ 
            isError = true;
            errorMessage = this.termMinError.replace("{n}",minimumTerm);
        }
        //Term cannot be more than 'n' for this frequency (replace n as per above logic based on the frequency selected by user)//CT-25943,CT-25942
        else if(this.smeTermLoanQuoteWrapper.quoteInput.termMonths && maximumTerm && this.smeTermLoanQuoteWrapper.quoteInput.termMonths > maximumTerm ){ 
            isError = true;
            errorMessage = this.label.termMaxLengthErrorLabel;
            errorMessage = errorMessage.replace("{n}",maximumTerm);
        }
        //Must be divisible by 'n' for this frequency  (replace n as per above logic based on the frequency selected by user) 
        else if(termDivisibility && (this.smeTermLoanQuoteWrapper.quoteInput.termMonths % termDivisibility != 0)){ 
            isError = true;
            errorMessage = this.label.termHelpTextLabel;
            errorMessage = errorMessage.replace("{n}",termDivisibility);
        }
        inputTermLength.setCustomValidity("");
        inputTermLength.reportValidity();
        this.isPeriodMonthsDisable = false;
        if(isError){
            this.isPeriodMonthsDisable = true;
            inputTermLength.setCustomValidity(errorMessage);
            inputTermLength.reportValidity();
        }
        return !isError; //CT-24021
    }

    handleRepaymentStructureChange(event){
        this.handleFieldChange(event);
        if(event.target.value !== undefined){
            //CT-24020 Start
            this.noOfseasonalMonthsSelected = 0;
            this.isSeasonalMonthsInvalid = false;
            this.seasonalMonthsErrorMsg = '';
            //CT-24020 End

            this.isRepaymentStructureSelected = true;
            this.repaymentFrequencyOptions = this.repaymentStructureFrequencyMap.get(event.target.value);
            this.smeRepaymentList = this.repaymentTypeMap.get(event.target.value);

            //Resetting Repayment frequency with its helptext and Term on repayment structure change 
            //CT-24883 start
            this.smeTermLoanQuoteWrapper.quoteInput.repaymentFrequency = this.label.monthlyLabel;
            this.termHelpText = '';
            if(this.smeTermLoanQuoteWrapper.quoteInput.termMonths){
                //The below method calls validation of term months as well
                this.resetPeriodMonths();
            }
            //CT-24883 end
            //CT-24302 start
            this.isMinFRDpresent =(this.smeTermLoanQuoteWrapper.quoteInput.repaymentStructure == this.label.seasonalLabel);
            
            //since onload for deferred , min and max FRD is not required 
            //isMinMaxFRDNotPresent is set to true once deferred period months are entered by user or autopopulated
            this.isMinMaxFRDNotPresent = (this.smeTermLoanQuoteWrapper.quoteInput.repaymentStructure == this.label.deferredAnnuity);
            this.isMinMaxFRDpresent = (this.smeTermLoanQuoteWrapper.quoteInput.repaymentStructure != this.label.seasonalLabel
                && this.smeTermLoanQuoteWrapper.quoteInput.repaymentStructure != this.label.deferredAnnuity);
            
            //setMinMaxDateForFRD called to handle scenario on change of repayment structure, repayment frequency defaults to monthly
            this.setMinMaxDateForFRD(null);

            //Reset the first repayment date on change of repayment structure
            this.resetFirstRepaymentDate(); //CT-24303                   
            //CT-24302 end

            //reset the error message on repayment structure - NCFL-3828
            let inputField = this.template.querySelector(".repaymentStructureClass");
            inputField.setCustomValidity("");
            inputField.reportValidity();
            
        }
   
     }

    handleRepaymentFrequencyChange(event){
        this.handleFieldChange(event);
        if( this.smeTermLoanQuoteWrapper.quoteInput.termMonths){
            //Resetting term months on repayment frequency change and removing the errors
            this.smeTermLoanQuoteWrapper.quoteInput.termMonths = null;
            let inputTermMonthsField = this.template.querySelector(".termMonthsClass");
            inputTermMonthsField.setCustomValidity("");
            inputTermMonthsField.reportValidity();

            //Resetting period months on repayment frequency change since term months are reset
            this.evaluatePeriodMonths(null);         
            this.isPeriodMonthsDisable = true;
        }        
        
        //CT-24302 start
        //Reset the first repayment date on change of repayment structure
        this.resetFirstRepaymentDate(); //CT-24303
        this.setMinMaxDateForFRD(null);
        //CT-24302 end

        this.termHelpText = '';
        if(this.smeTermLoanQuoteWrapper.quoteInput.repaymentFrequency != this.label.monthlyLabel){
            //CT-25943,25942
            let divisibility;
            let repaymentFrequencyList = this.repaymentFrequencyMap.get(this.smeTermLoanQuoteWrapper.quoteInput.repaymentStructure + ':' + this.smeTermLoanQuoteWrapper.quoteInput.repaymentFrequency + ':' + this.label.rateTypeFixedLabel + ':' + this.smeTermLoanQuoteWrapper.quoteInput.propositionType);
            if(repaymentFrequencyList){
                divisibility = repaymentFrequencyList[0].AIB_TermDivisibility__c;
            }
            if(divisibility){
                this.termHelpText = this.label.termHelpTextLabel;
                this.termHelpText = this.termHelpText.replace("{n}",divisibility);
            }
        }
    }

    handleSeasonalClick(event){
        if(event.target.variant == "neutral"){
            event.target.variant = "brand";
            this.noOfseasonalMonthsSelected++; //CT-24020
            this.selectedMonths.add(this.monthMap.get(event.target.label));
        }else{
            event.target.variant = "neutral";
            this.noOfseasonalMonthsSelected--; //CT-24020
            if(this.selectedMonths.has(this.monthMap.get(event.target.label))){
                this.selectedMonths.delete(this.monthMap.get(event.target.label));
            }
        }

    }
    //CT-23964    
    handlePeriodMonthsChange(event){
        if(this.smeRepaymentList){
            for(var i = 0; i < this.smeRepaymentList.length; i++){
                if(this.smeRepaymentList[i].AIB_PeriodMonthsDataSetId__c === event.target.dataset.id){
                    //CT-24303 start
                    if(this.smeRepaymentList[i].AIB_PeriodMonthsValue__c != event.target.value && this.smeTermLoanQuoteWrapper.quoteInput.repaymentStructure == this.label.deferredAnnuity){
                        this.resetFirstRepaymentDate();
                    }
                    this.smeRepaymentList[i].AIB_PeriodMonthsValue__c = event.target.value;
                    
                    if(this.smeTermLoanQuoteWrapper.quoteInput.repaymentStructure == this.label.deferredAnnuity){
                        //Reset FRD if period months are changed, commented resetFRD for one issue
                        if(event.target.dataset.id && event.target.dataset.id.startsWith(this.smeRepaymentList[i].DeveloperName.toLowerCase())){
                            this.isMinMaxFRDpresent = true;
                            this.isMinMaxFRDNotPresent = false;
                            
                            if(!isNaN(parseInt(this.smeRepaymentList[0].AIB_PeriodMonthsValue__c))){
                                this.setMinMaxDateForFRD(parseInt(this.smeRepaymentList[0].AIB_PeriodMonthsValue__c));
                        }
                        }
                    }//CT-24303 end 
               }               
            }
        }
        this.validatePeriodMonths(event.target.dataset.id,"[data-id="+event.target.dataset.id+"]");
    }

    //CT-24302
    handleFirstRepaymentDateChange(event){
        if(this.smeRepaymentList){
            for(var i = 0; i < this.smeRepaymentList.length; i++){
                if(this.smeRepaymentList[i].AIB_FirstRepaymentDateDataSetId__c === event.target.dataset.id){
                    this.smeRepaymentList[i].AIB_FirstRepaymentDateValue__c  = event.target.value;
                }                
            }
        }        
    }

    //CT-24303
    handleFirstRepaymentDateBlur(event){
        let isFirstRepaymentDateValid = this.validateFirstRepaymentDate(event.target.dataset.id,"[data-id="+event.target.dataset.id+"]"); 
        if(isFirstRepaymentDateValid){
            //Highlighting the seasonal month according to the index
            if(event.target.value && this.smeTermLoanQuoteWrapper.quoteInput.repaymentStructure == this.label.seasonalLabel){
                //CT-24303 Reset seasonal month button selected on chnage of Firstrepayment date
                let inputFields = this.template.querySelectorAll(".seasonalMonthBtns");
                inputFields.forEach(inputField => {

                    if(inputField.variant != 'neutral'){
                        inputField.variant = 'neutral';
                        this.noOfseasonalMonthsSelected--;
                        this.selectedMonths.delete(this.monthMap.get(inputField.label)); 
                    }
                });
                let parseDate = new Date(event.target.value);
                let seasonalMonth = parseDate.getMonth();
                let seasonalMonthBtn = this.template.querySelector("[data-monthnumber='"+seasonalMonth+"']");
                //checking  if selected month button is already highlighted  
                if(seasonalMonthBtn.variant != 'brand'){
                    seasonalMonthBtn.variant = 'brand';
                    this.noOfseasonalMonthsSelected++;
                    this.selectedMonths.add(this.monthMap.get(seasonalMonthBtn.label));
                   }
            }
        }
    }

    //CT-24021
    handleAmountBlur(event){
        if(event.target.value){
            event.target.value = parseFloat(event.target.value).toFixed(2);
            this.handleFieldChange(event);
        }
        //CT-25943,25942
        let isAmountValid = this.validateAmount();
        if(isAmountValid){
            this.revaluateTermAndPeriodMonths();
            this.setMinMaxDateForFRD(null);
        }
    }

    revaluateTermAndPeriodMonths(){
        if(this.smeTermLoanQuoteWrapper.quoteInput.termMonths != null){
            let isTermMonthsValid = this.validateTermMonths();
            if(isTermMonthsValid && (this.smeTermLoanQuoteWrapper.quoteInput.repaymentStructure == this.label.annuityCILabel || this.smeTermLoanQuoteWrapper.quoteInput.repaymentStructure == this.label.seasonalLabel)){
                this.evaluatePeriodMonths(this.smeTermLoanQuoteWrapper.quoteInput.termMonths);
            }         
            this.isPeriodMonthsDisable = false;
            
        }
        else{
            this.isPeriodMonthsDisable = true;
        }        
    }

    handleAmountChange(event){
       
        this.handleFieldChange(event); 
    }

    validatePeriodMonths(targetInputCmpDataSetId, querySelectorVar){
        let isError = false;
        let errorMessage = '';
        let periodMinError = this.label.periodMonthsMinLengthError;
        let divisibilityError = this.label.termHelpTextLabel;
        //CT-25943,25942-Start
        let divisibility,minimumPeriod;
        let repaymentFrequencyList = this.repaymentFrequencyMap.get(this.smeTermLoanQuoteWrapper.quoteInput.repaymentStructure + ':' + 
        this.smeTermLoanQuoteWrapper.quoteInput.repaymentFrequency + ':' + 
        this.smeTermLoanQuoteWrapper.quoteInput.rateType + ':' + this.smeTermLoanQuoteWrapper.quoteInput.propositionType);
        if(repaymentFrequencyList){
            repaymentFrequencyList.forEach(frequency => {
                if(this.smeTermLoanQuoteWrapper.quoteInput.amount && parseFloat(this.smeTermLoanQuoteWrapper.quoteInput.amount) >= parseFloat(frequency.AIB_SMEAmountValidation__r.AIB_MinimumAmount__c) && 
                parseFloat(this.smeTermLoanQuoteWrapper.quoteInput.amount) <= parseFloat(frequency.AIB_SMEAmountValidation__r.AIB_MaximumAmount__c)){
                    divisibility = frequency.AIB_TermDivisibility__c;   
                    minimumPeriod = frequency.AIB_MinimumPeriodMonths__c; 
                }
            });
        }
        //CT-25943,25942-End
        let inputFields = this.template.querySelectorAll(querySelectorVar);
        inputFields.forEach(inputField => {           
                //Period months is required field
                if(inputField.value.length == 0){
                    isError = true;
                    errorMessage = this.periodMonthsErrorLabel;
                }
                //Period months should not accept decimal
                else if(inputField.value % 1 != 0){
                    isError = true;
                    errorMessage = this.label.termErrorLabel;
                }                
                else if(inputField.value && parseInt(inputField.value) < minimumPeriod){ 
                    isError = true;
                    errorMessage = periodMinError.replace("{n}",minimumPeriod);
                } 
                else if(inputField.value && parseInt(inputField.value) >= this.smeTermLoanQuoteWrapper.quoteInput.termMonths){ 
                    isError = true;
                    errorMessage = this.label.maxPeriodMonthsError;
                } 
                //Must be divisible by 'n' for this frequency  (replace n as per above logic based on the frequency selected by user) 
                else if(divisibility && (parseInt(inputField.value) % divisibility != 0)){ 
                    isError = true;
                    errorMessage = divisibilityError.replace("{n}",divisibility);
                }
                inputField.setCustomValidity("");
                inputField.reportValidity();
                if(isError){
                    inputField.setCustomValidity(errorMessage);
                    inputField.reportValidity();
                }
                else if(targetInputCmpDataSetId){ //CT-24021
                    this.autoPopulatePeriodMonths(targetInputCmpDataSetId,inputField);
                } 
        });
        return !isError; //CT-24021
    }
    
    //Autopopulate the other row of period months and remove any existing validation on the other row
    autoPopulatePeriodMonths(targetInputCmpDataSetId,inputField){
        let isTermMonthsValid = this.validateTermMonths();
        //If Term is Valid and one of period months entry is valid, autopopulate periodMonths of repaymentType
        if (isTermMonthsValid){
              if(this.smeRepaymentList){
                    let periodMonthsTotal = 0;
                    for(var i = 0; i < this.smeRepaymentList.length; i++){
                        if(this.smeRepaymentList[i].AIB_PeriodMonthsDataSetId__c != targetInputCmpDataSetId){
                            let otherPeriodRow = this.template.querySelector("[data-id="+this.smeRepaymentList[i].AIB_PeriodMonthsDataSetId__c+"]");
                            otherPeriodRow.setCustomValidity("");
                            otherPeriodRow.reportValidity();
                            this.smeRepaymentList[i].AIB_PeriodMonthsValue__c = this.smeTermLoanQuoteWrapper.quoteInput.termMonths - parseInt(inputField.value);
                            //CT-24303 start
                            //Below code is required when CnI is entered first by user
                            if(this.smeTermLoanQuoteWrapper.quoteInput.repaymentStructure == this.label.deferredAnnuity
                                && otherPeriodRow.dataset.id && otherPeriodRow.dataset.id.startsWith(this.smeRepaymentList[i].DeveloperName.toLowerCase())
                                && !isNaN(parseInt(this.smeRepaymentList[0].AIB_PeriodMonthsValue__c))){
                                    this.setMinMaxDateForFRD(parseInt(this.smeRepaymentList[0].AIB_PeriodMonthsValue__c));
                                }
                            //CT-24303 end
                        }
                        periodMonthsTotal += parseInt(this.smeRepaymentList[i].AIB_PeriodMonthsValue__c);
                    }
                    if(periodMonthsTotal != this.smeTermLoanQuoteWrapper.quoteInput.termMonths){
                        inputField.setCustomValidity(this.label.sumOfPeriodMonthsError);
                        inputField.reportValidity();
                    }
                }
          }

    }

    // This would validate term months and set period months based on the repayment structure selected
    // validateTermMonths method will update the errormessage if repayment structure or repayment frequency change when the term stays as it is 
    resetPeriodMonths(){
        let isTermMonthsValid = this.validateTermMonths();
            if(isTermMonthsValid){
                if(this.smeTermLoanQuoteWrapper.quoteInput.repaymentStructure == this.label.annuityCILabel || this.smeTermLoanQuoteWrapper.quoteInput.repaymentStructure == this.label.seasonalLabel){
                    this.evaluatePeriodMonths(this.smeTermLoanQuoteWrapper.quoteInput.termMonths);
                }else if(this.smeTermLoanQuoteWrapper.quoteInput.repaymentStructure == this.label.interestOnlyAnnuity || this.smeTermLoanQuoteWrapper.quoteInput.repaymentStructure == this.label.deferredAnnuity) {
                    this.evaluatePeriodMonths(null);              
                }
            }   
    }

    //CT-24021,24020
    @api
    handleCalculateAndSaveValidations() {
        let isAllValid = false;
        let isSeasonalMonthsValid = true; 

        //CT-24021
        let isPeriodMonthsValid = true;
        let isAmountValid = this.validateAmount();               
        //CT-25943,25942
        let isTermMonthsValid = this.validateTermMonths();
        let isEtpNewMoneyValid=this.validateEtpNewMoney();//CT-26160
        let isRepaymentStructureValid = (this.smeTermLoanQuoteWrapper.quoteInput.userJurisdiction === this.label.ROIJurisdictionLabel) ?
                                         this.validateRepaymentStructure() : true; //NCFL-3828
        let isRequiredFieldsValid = this.validateMandatoryFields(); 
        if(isTermMonthsValid && this.smeTermLoanQuoteWrapper.quoteInput.repaymentStructure == this.label.annuityCILabel || this.smeTermLoanQuoteWrapper.quoteInput.repaymentStructure == this.label.seasonalLabel){
            this.evaluatePeriodMonths(this.smeTermLoanQuoteWrapper.quoteInput.termMonths);
        }        
        let isFirstRepaymentDateValid = this.validateFirstRepaymentDate(null,".repaymentDateClass");
        
        this.smeTermLoanQuoteWrapper.quoteInput.isRepaymentStructureChanged = false; // CT-27367
        if(this.smeTermLoanQuoteWrapper.quoteId != this.label.newQuoteLabel){
            if(this.smeTermLoanQuoteWrapper.quoteInput.rateType != this.existingRateType){
                this.smeTermLoanQuoteWrapper.quoteInput.isRateTypeChanged = true;
            }
            else{
                this.smeTermLoanQuoteWrapper.quoteInput.isRateTypeChanged = false;
            }

            // CT-27367
            if(this.smeTermLoanQuoteWrapper.quoteInput.repaymentStructure != this.existingRepaymentStructure){
                this.smeTermLoanQuoteWrapper.quoteInput.isRepaymentStructureChanged = true;
            }

            // CT-30654
            if(this.smeTermLoanQuoteWrapper.quoteInput.amount != this.existingAmount){
                this.smeTermLoanQuoteWrapper.quoteInput.isAmountChanged = true;
            }
            else{
                this.smeTermLoanQuoteWrapper.quoteInput.isAmountChanged = false;
            }
            //CT-31153
            if(this.smeTermLoanQuoteWrapper.quoteInput.isRepaymentStructureChanged ||
                this.smeTermLoanQuoteWrapper.quoteInput.isRateTypeChanged ||
                this.smeTermLoanQuoteWrapper.quoteInput.periodMonths != this.existingPeriodMonths||
                this.selectedMonths.size != this.existingSeasonalMonths.length||
                this.smeTermLoanQuoteWrapper.quoteInput.repaymentFrequency != this.existingRepaymentFrequency ||
                this.smeTermLoanQuoteWrapper.quoteInput.termMonths != this.existingTermMonths
                 ){
                this.smeTermLoanQuoteWrapper.quoteInput.isFieldChanged = true;
            }
            else{
                this.smeTermLoanQuoteWrapper.quoteInput.isFieldChanged = false;
            }
            
        }
        if(this.smeTermLoanQuoteWrapper.quoteInput.repaymentStructure == this.label.interestOnlyAnnuity || this.smeTermLoanQuoteWrapper.quoteInput.repaymentStructure == this.label.deferredAnnuity) {
            isPeriodMonthsValid = this.validatePeriodMonths(null,".periodMonthsClass");
        }
        //CT-26384
        let repaymentCalcMap = new Map(); 
        for(let i = 0; i < this.smeRepaymentList.length; i++){
            repaymentCalcMap.set(this.smeRepaymentList[i].DeveloperName,this.smeRepaymentList[i]);
        }
        this.smeTermLoanQuoteWrapper.quoteInput.repaymentTypeList.forEach(repaymentType => {
            if(repaymentType.AIB_RepaymentStructure__r.AIB_Label__c == this.smeTermLoanQuoteWrapper.quoteInput.repaymentStructure){
                repaymentType.AIB_PeriodMonthsValue__c  = repaymentCalcMap.get(repaymentType.DeveloperName).AIB_PeriodMonthsValue__c;
                repaymentType.AIB_FirstRepaymentDateValue__c  = repaymentCalcMap.get(repaymentType.DeveloperName).AIB_FirstRepaymentDateValue__c;
            }
        });
 
        //CT-24020        
        if(this.smeTermLoanQuoteWrapper.quoteInput.repaymentStructure == this.label.seasonalLabel){
            isSeasonalMonthsValid = this.validateSeasonalMonths();
            if(isSeasonalMonthsValid){
                this.smeTermLoanQuoteWrapper.quoteInput.repaymentTypeList.forEach(repaymentType => {
                    if(repaymentType.AIB_RepaymentStructure__r.AIB_Label__c == this.label.seasonalLabel){
                        repaymentType.AIB_SeasonalMonthsValue__c = Array.from(this.selectedMonths).sort((a,b) => a-b).join(','); //CT-27367            }
                    }
                });
            }
        }

        //added isRepaymentStructureValid as part of NCFL-3828
        isAllValid = isRequiredFieldsValid && isTermMonthsValid && isPeriodMonthsValid && 
                        isAmountValid && isRepaymentStructureValid && isSeasonalMonthsValid && 
                        isFirstRepaymentDateValid && isEtpNewMoneyValid;
        

        if(isAllValid){
            const callBackSaveQuoteEvent = new CustomEvent("callbacksavequote", {
                detail: this.smeTermLoanQuoteWrapper
            });
            this.dispatchEvent(callBackSaveQuoteEvent);
        }
        //return isAllValid;
    }

    //CT-24020,24021
    validateSeasonalMonths(){
        this.isSeasonalMonthsInvalid = false;
        this.seasonalMonthsErrorMsg = '';
        //if repayment structure is seasonal then only check
        //Please select minimum 2 seasonal months
        if(this.noOfseasonalMonthsSelected < 2){
            this.isSeasonalMonthsInvalid = true;
            this.seasonalMonthsErrorMsg = this.label.minSeasonalMonthsError;
        }
        //For seasonal payments you can select a maximum of 11 months in a year
        else if(this.noOfseasonalMonthsSelected > 11){
            this.isSeasonalMonthsInvalid = true;
            this.seasonalMonthsErrorMsg = this.label.maxSeasonalMonthsError;
        }
        return !this.isSeasonalMonthsInvalid; //CT-24021
    }
    isLeapYear(year) { 
        return (((year % 4 === 0) && (year % 100 !== 0)) || (year % 400 === 0)); 
    }
    
    getDaysInMonth(year, month) {
        return [31, (this.isLeapYear(year) ? 29 : 28), 31, 30, 31, 30, 31, 31, 30, 31, 30, 31][month];
    }
    
    addMonths(date, value) {
        let d = new Date(date),
            n = date.getDate();
        d.setDate(1);
        d.setMonth(d.getMonth() + value);
        d.setDate(Math.min(n, this.getDaysInMonth(d.getFullYear(), d.getMonth())));
        return d;
    }
    //CT-24302,//CT-25943,CT-25942
    //set min, max and error message for first repayment date according to the repayment structure and repayment frequency
    setMinMaxDateForFRD(deferredPeriodMonths){
        let minimumDate = new Date();
        let maximumDate = new Date();           
        let frdErrorMessage = '';
        let minimumFRDDays,maximumDays;
        if(this.smeTermLoanQuoteWrapper.quoteInput.rateType && this.smeTermLoanQuoteWrapper.quoteInput.amount){        
            let repaymentFrequencyList = this.repaymentFrequencyMap.get(this.smeTermLoanQuoteWrapper.quoteInput.repaymentStructure + ':' + this.smeTermLoanQuoteWrapper.quoteInput.repaymentFrequency + ':' + this.smeTermLoanQuoteWrapper.quoteInput.rateType + ':' + this.smeTermLoanQuoteWrapper.quoteInput.propositionType);
            if(repaymentFrequencyList){
                repaymentFrequencyList.forEach(frequency => {
                    if(parseFloat(this.smeTermLoanQuoteWrapper.quoteInput.amount) >= parseFloat(frequency.AIB_SMEAmountValidation__r.AIB_MinimumAmount__c) && 
                    parseFloat(this.smeTermLoanQuoteWrapper.quoteInput.amount) <= parseFloat(frequency.AIB_SMEAmountValidation__r.AIB_MaximumAmount__c)){
                    minimumFRDDays = frequency.AIB_MinimumFRDDays__c; 
                    maximumDays   = frequency.AIB_MaximumFRDDays__c; 
                    }
                });
            }
            if((deferredPeriodMonths && this.smeTermLoanQuoteWrapper.quoteInput.repaymentStructure == this.label.deferredAnnuity) || this.smeTermLoanQuoteWrapper.quoteInput.repaymentStructure != this.label.deferredAnnuity){
                if(deferredPeriodMonths && this.smeTermLoanQuoteWrapper.quoteInput.repaymentStructure == this.label.deferredAnnuity){        
                    minimumDate = this.addMonths(minimumDate, deferredPeriodMonths);
                    minimumDate.setDate(minimumDate.getDate() + 1);
                }
                else if(minimumFRDDays){
                    let minimumDays = minimumFRDDays;
                    minimumDate.setDate(minimumDate.getDate() + minimumDays);
                }
            
                this.minFRD = minimumDate.toLocaleDateString("fr-CA");
                if(this.smeTermLoanQuoteWrapper.quoteInput.repaymentStructure != this.label.seasonalLabel){
                    maximumDate = new Date(minimumDate);
                    if(maximumDays){
                        maximumDate.setDate(minimumDate.getDate()  + maximumDays);
                    }
                    this.maxFRD = maximumDate.toLocaleDateString("fr-CA");
                    frdErrorMessage = this.label.repaymentDateErrorLabel.replace('{minDate}', minimumDate.toLocaleDateString('en-US', {day: "numeric",month: "short", year:"numeric"}));
                    frdErrorMessage = frdErrorMessage.replace('{maxDate}', maximumDate.toLocaleDateString('en-US', {day: "numeric",month: "short", year:"numeric"}));
                }
                else{
                    frdErrorMessage = this.label.seasonalRepaymentDateErrorLabel.replace('{minDate}',minimumDate.toLocaleDateString('en-US', {day: "numeric",month: "short", year:"numeric"}));
                }
                this.frdError = frdErrorMessage;
            }
        }
    }

    //CT-25943,25942
    setMinMaxAmount(){ 
        let repaymentFrequencyList = this.repaymentFrequencyMap.get(this.smeTermLoanQuoteWrapper.quoteInput.repaymentStructure + ':' + this.smeTermLoanQuoteWrapper.quoteInput.repaymentFrequency + ':' + this.smeTermLoanQuoteWrapper.quoteInput.rateType + ':' + this.smeTermLoanQuoteWrapper.quoteInput.propositionType);
        if(repaymentFrequencyList){
            this.minAmount = parseFloat(repaymentFrequencyList[0].AIB_SMEAmountValidation__r.AIB_MinimumAmount__c);
            this.maxAmount = parseFloat(repaymentFrequencyList[0].AIB_SMEAmountValidation__r.AIB_MaximumAmount__c);
            repaymentFrequencyList.forEach(frequency => {
                if(parseFloat(frequency.AIB_SMEAmountValidation__r.AIB_MinimumAmount__c) < this.minAmount){
                    this.minAmount = parseFloat(frequency.AIB_SMEAmountValidation__r.AIB_MinimumAmount__c);
                }
                if(this.maxAmount < parseFloat(frequency.AIB_SMEAmountValidation__r.AIB_MaximumAmount__c)){
                    this.maxAmount = parseFloat(frequency.AIB_SMEAmountValidation__r.AIB_MaximumAmount__c);
                } 
            });
        }
    }

    //Green POC 
    //used to reevaluate amount field validations on proposition type change via picklist or replace customer
    @api
    handlePropositionTypeChangeOnParent(propTypeParent) {
        this.smeTermLoanQuoteWrapper.quoteInput.propositionType = propTypeParent;
        /*if(this.greenTransitionLabelsSet.has(propTypeParent)){
            this.smeTermLoanQuoteWrapper.quoteInput.rateType = this.label.rateTypeVariableLabel;    
        }*/
        this.revaluationOnRateTypeChange();
    }

    //CT-25943,25942
    handleRateTypeChange(event){
        this.handleFieldChange(event);
        //Green POC
        this.revaluationOnRateTypeChange();
    }
    //Green POC
    revaluationOnRateTypeChange(){
        this.revaluateTermAndPeriodMonths();
        this.setMinMaxAmount();

        //CT-37620
        if(this.smeTermLoanQuoteWrapper.quoteInput.amount){
        let isAmountValid = this.validateAmount();
            if(isAmountValid){
                this.setMinMaxDateForFRD(null);
            }
        }
    }
    //CT-24302
    //reset first repayment date and removal of erros
    resetFirstRepaymentDate(){
        if(this.smeRepaymentList){
            for(var i = 0; i < this.smeRepaymentList.length; i++){
                    this.smeRepaymentList[i].AIB_FirstRepaymentDateValue__c = null;
            }
            //Removal of errors
            let inputFRDFields = this.template.querySelectorAll('.repaymentDateClass');
            inputFRDFields.forEach(inputFRDField => {
                inputFRDField.value = null;
                inputFRDField.setCustomValidity("");
                inputFRDField.reportValidity();
            });
        }      
    }
    
    //CT-24303
    validateFirstRepaymentDate(targetInputCmpDataSetId ,querySelectorVar){
        let isError = false;
        let errorMessage = '';
        let inputFields = this.template.querySelectorAll(querySelectorVar);
        inputFields.forEach(inputField => {
            let inputtedDate = new Date(inputField.value);
            inputField.setCustomValidity("");
            inputField.reportValidity();
            if(inputField.value.length == 0){
                isError = true;
                errorMessage = this.firstRepaymentDateErrorLabel;                
            }
            else if(!inputField.checkValidity()) {
                inputField.reportValidity();
                isError = true;
            }
                if(isError){
                    inputField.setCustomValidity(errorMessage);
                    inputField.reportValidity();
                }
        });
        return !isError;  //CT-24021
    }

    //CT-24021, CT-25943, CT-25942
    validateAmount(){     
        let isError = false;
        let errorMessage = '';
        let inputAmount = this.template.querySelector(".amountClass");
        let amount = this.smeTermLoanQuoteWrapper.quoteInput.amount;
        let parsedAmount = amount ? parseFloat(amount) : null; 
        let amountError = this.smeTermLoanQuoteWrapper.quoteInput.amountValidationError;
        if(this.smeTermLoanQuoteWrapper.quoteInput.rateType){
            if(amount && (parsedAmount < this.minAmount || parsedAmount > this.maxAmount)){
                let mapObj = {
                    "{min}":this.minAmount,
                    "{max}":this.maxAmount
                };
                isError = true;
                errorMessage = amountError.replace(/{min}|{max}/gi, function(matched){
                    return mapObj[matched];
                });
            }
        }
        inputAmount.setCustomValidity("");
        inputAmount.reportValidity();
        if(isError){
            inputAmount.setCustomValidity(errorMessage);
            inputAmount.reportValidity();
        }
        return !isError;
    }

    //CT-25943,CT-25942
    validateRateType(){
        let isValid = true;
        let inputFields = this.template.querySelectorAll('.rateTypeClass');
        inputFields.forEach(inputField => {
            if(!inputField.checkValidity()) {
                inputField.reportValidity();
                isValid = false;
            }
        });
        return isValid;
     
    }
    //CT-24021
    validateMandatoryFields(){
        let isValid = true;
        let inputFields = this.template.querySelectorAll('.termLoanInputField');
        //let inputFields = this.template.querySelectorAll('lightning-input');
        inputFields.forEach(inputField => {
            if(!inputField.checkValidity()) {
                inputField.reportValidity();
                isValid = false;
            }
        });
        return isValid;
    }
    //CT-26160
    validateEtpNewMoney(){
        let isAmountFieldValid = this.validateAmount(); 
        let isError = false;
        if(isAmountFieldValid){
            let errorMessage;
            let etpNewMoneyValue=this.smeTermLoanQuoteWrapper.quoteInput.etpNewMoney;
            let inputEtpNewMoney = this.template.querySelector(".etpNewMoneyclass");
            let parsedEtpAmount = etpNewMoneyValue ? parseFloat(etpNewMoneyValue): null;
            let amount = this.smeTermLoanQuoteWrapper.quoteInput.amount;
            let amountValue = amount ? parseFloat(amount) : null;
            if(!etpNewMoneyValue){
                isError = true;
                if(this.isROIJurisdiction){
                    errorMessage =this.label.etpNewMoneyLabel.slice(0,3)+this.label.etpNewMoneyLabel.toLowerCase().slice(3)+" " + this.label.etpNewMoneyBlankValidationErrorLabel;;
                }
                else{
                    errorMessage = this.label.newMoneyFieldLabel.charAt(0).toUpperCase()+this.label.newMoneyFieldLabel.toLowerCase().slice(1)+" " + this.label.etpNewMoneyBlankValidationErrorLabel;
                    
                }
            }
            if( etpNewMoneyValue &&  (parsedEtpAmount < 0 || parsedEtpAmount > amountValue)){ 
                isError = true;
                if(this.isROIJurisdiction){
                    errorMessage =this.label.etpNewMoneyLabel.slice(0,3)+this.label.etpNewMoneyLabel.toLowerCase().slice(3)+" " + this.label.etpNewMoneyValidationErrorLabel;
                }
                else{
                    errorMessage = this.label.newMoneyFieldLabel.charAt(0).toUpperCase()+this.label.newMoneyFieldLabel.toLowerCase().slice(1)+" " + this.label.etpNewMoneyValidationErrorLabel;
                    
                }
            }
            if(isError){
                inputEtpNewMoney.setCustomValidity(errorMessage);
                inputEtpNewMoney.reportValidity();
            }else{
                inputEtpNewMoney.setCustomValidity("");
                inputEtpNewMoney.reportValidity();
            }
        } 
        return !isError;
    }
     //CT-26160
    handleEtpNewMoneyBlur(event){
        if(event.target.value){
            event.target.value = parseFloat(event.target.value).toFixed(2);
            this.handleFieldChange(event);
        }
        this.validateEtpNewMoney();
    }
     
    handleEtpNewMoneyChange(event){
        
        this.handleFieldChange(event);
    }
    
    //Method to validate Repayment Structure as per NCFL-3828
    validateRepaymentStructure(){
        let isError = false;
        let amount = Number(this.smeTermLoanQuoteWrapper.quoteInput.amount);
        let rateTye = this.smeTermLoanQuoteWrapper.quoteInput.rateType;
        let termMonth = Number(this.smeTermLoanQuoteWrapper.quoteInput.termMonths);
        let repaymentStructure = this.smeTermLoanQuoteWrapper.quoteInput.repaymentStructure;
        let propositionType = this.smeTermLoanQuoteWrapper.quoteInput.propositionType; //Green loan poc
    
        isError = (propositionType == this.label.standardLabel && rateTye === this.label.rateTypeVariableLabel && amount <= Number(this.label.quoteVariableAmount)
            && termMonth <= Number(this.label.quoteVariableTerm) && 
                        repaymentStructure !== this.label.quoteRepayInterestOnlyBullet) ? true : false;

        if(isError){
            let inputRepaymentStructure = this.template.querySelector(".repaymentStructureClass");
            inputRepaymentStructure.setCustomValidity(this.label.AIB_QuoteVariableRepaymentError);
            inputRepaymentStructure.reportValidity();
        }
        return !isError;
    }
}

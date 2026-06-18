# PROFIT-CENTER-SUMMARY---ODATA
PROFIT CENTER SUMMARY - ODATA
<img width="1346" height="797" alt="image" src="https://github.com/user-attachments/assets/6bbbe618-6d85-46e7-9a5e-c75effccae3b" />
************************************************************************************************************************************
@AbapCatalog.viewEnhancementCategory: [#NONE]
@AccessControl.authorizationCheck: #CHECK
@EndUserText.label: 'OB SAP to BA- PCA Main'
@Metadata.ignorePropagatedAnnotations: true
@ObjectModel.usageType:{
    serviceQuality: #X,
    sizeCategory: #S,
    dataClass: #MIXED
}
@VDM.viewType: #BASIC
define view entity ZFI_PCA_MAIN
  as select from ZFI_PCA_SUMMARY_DATA

{
  key rldnr,
  key rbukrs,
  key gjahr,
  key racct,
  key prctr,
  key drcrk,
  key poper,
  key blart,
  key period,
  key zzk_ac_rev01_cob,
  key zzk_ac_rev02_cob,
  key rmvct,
  key currency,
      @Semantics.amount: { currencyCode: 'currency' }
      sum ( amount ) as amount

}
group by
  rldnr,
  rbukrs,
  gjahr,
  racct,
  prctr,
  drcrk,
  poper,
  blart,
  period,
  zzk_ac_rev01_cob,
  zzk_ac_rev02_cob,
  rmvct,
  currency;
****************************************************************************************************************************************
<img width="1375" height="800" alt="image" src="https://github.com/user-attachments/assets/8cd6ad8c-28c0-4206-9fcd-7364c574658c" />
*****************************************CONSUMPTION VIEW*********************************************************************************
@AccessControl.authorizationCheck: #CHECK
@EndUserText.label: 'Consumption view for PCA Summary'
@Search.searchable: true
@Metadata.allowExtensions: true
@VDM.viewType: #CONSUMPTION
@ObjectModel.usageType:{
    serviceQuality: #X,
    sizeCategory: #S,
    dataClass: #MIXED
}
@OData.publish: true
define view entity ZFI_C_PCA_SUMMARY
  as select from ZFI_I_PCA_SUMMARY as PCA_SUMMARY
{
  key     PCA_SUMMARY.rbukrs           as CompanyCode,
  key     PCA_SUMMARY.rldnr            as Ledger,
          @Search.defaultSearchElement: true
          @Consumption.filter:{ selectionType: #SINGLE }
  key     PCA_SUMMARY.gjahr            as FiscalYear,
          @Consumption.filter:{multipleSelections: true}
  key     PCA_SUMMARY.racct            as GLAccount,
          @Consumption.filter:{multipleSelections: true}
  key     PCA_SUMMARY.prctr            as ProfitCenter,
          @Consumption.filter:{ selectionType: #SINGLE }
  key     PCA_SUMMARY.poper            as Period,
          @Consumption.filter:{multipleSelections: true}
  key     PCA_SUMMARY.blart            as DocumentType,
  key     PCA_SUMMARY.period           as PeriodMonth,
          @Consumption.filter:{multipleSelections: true}
  key     PCA_SUMMARY.zzk_ac_rev01_cob as REV1,
          @Consumption.filter:{multipleSelections: true}
  key     PCA_SUMMARY.zzk_ac_rev02_cob as REV2,
          @Consumption.filter:{multipleSelections: true}
  key     PCA_SUMMARY.rmvct            as CTT,
          @Consumption.filter:{multipleSelections: true}
  key     PCA_SUMMARY.currency         as Currency,
          @Semantics.amount.currencyCode: 'currency'
          PCA_SUMMARY.amount           as Amount
}

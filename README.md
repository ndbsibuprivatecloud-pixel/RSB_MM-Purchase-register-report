# RSB_MM-Purchase-register-report
MM Purchase register report

Service definition

@EndUserText.label: 'Purchase report Service Def'
define service ZUI_MM_PURCHASE {
  expose ZC_PUR_REGS5_root;
  expose ZI_PUR_REGS5_root;
  expose ZI_PURCHASEREG_CUSTOM;
}
********************************
Data Definitions

@AccessControl.authorizationCheck: #NOT_REQUIRED
@EndUserText.label: 'Projection View Root'
//@Metadata.ignorePropagatedAnnotations: true
@Metadata.allowExtensions: true
define root view entity ZC_PUR_REGS5_root
  as projection on ZI_PUR_REGS5_root
{
  key Sap_inv,
  key lineitm,
  key Gjahr,
      ////      Itemuuid,
      SourceLedger,
      CompanyCode,
      AccountingDocument,
      LedgerGLLineItem,
      FiscalYear,
      //      Bukrs,
      //      Belnr,
      //      Buzei,
      //      Bukrs1,
      Supplier,
      Supp_Inv,
      Billofentry,
      Supp_invdat,
      Billentrydat,
      Postingdat,
      Exchange_rate,
      Currency,
      Gross_tot,
      Cross_ref,
      irreversed,
      compnay_code,
      Supname,
      Veborlegname,
      Statecode,
      Ven_cuntryname,
      POno,
      po_item,
      plantcode,
      item_no,
      Uom,
      inv_qty,
      @Semantics.quantity.unitOfMeasure : 'Meins'
      grnqty,
      zerror,
      Meins,
      Mat_des,
      Grn_doc,
      Grn_itm,
      Podate,
      Purchase_grp,
      Purchase_grpdes,
      Mon_no,
      MONTH_NAME,
      Description,
      gst,
      gst_elg,
      HSN,
      Hsn_des,
      foriegnbaseprice,
      port_des,
      Unit_rate,
      ////      headerid,
      gatepass_xblnr,
      Contain_id,
      gate_entry_no,
      Gateentrydat,
      Lr_no,
      Lr_date,
      ewaybill,
      ewaybilldate,
      Eirn_no,
      ReferenceDocument,
      ReferenceDocumentItem,
      Supplier1,
      asset_Number,
      CurrencyField,
      fright,
      oth_bas,
      tax_amt,
      FRE_PRO,
      TDS_sec,
      inco_term,
      Payment_terms,
      MaterialTypeCategory,
      waers,
      //      Ktosl,
      CGST,
      CGST_PER,
      SGST,
      SGST_PER,
      IGST,
      IGST_PER,
      ACC_DES,
      obj_gl,
      Inv_doc_typ,
      Asst_no,
      industry_class,
      Org_inv,
      Org_dat,
      NonGST_item,
      postingDate,
      acceptedqty,
      rejectedqty,
      ven_class,
      CityName,
      isreversecharge



}
***************************************************

@AccessControl.authorizationCheck: #NOT_REQUIRED
@EndUserText.label: 'Projection view for Purchase'
@Metadata.ignorePropagatedAnnotations: true
@Metadata.allowExtensions: true
define root view entity zc_pur_rep as projection on zi_pur_rootview
{
    key SourceLedger,
    key CompanyCode,
    key FiscalYear,
    key AccountingDocument,
    key LedgerGLLineItem
    
}
*************************************************
@AbapCatalog.viewEnhancementCategory: [#NONE]
@AccessControl.authorizationCheck: #NOT_REQUIRED
@EndUserText.label: 'BSET View'
@Metadata.ignorePropagatedAnnotations: true
@ObjectModel.usageType:{
    serviceQuality: #X,
    sizeCategory: #S,
    dataClass: #MIXED
}
define view entity ZI_BSET_TAB
  as select from bset
    inner join   t001 on t001.bukrs = bset.bukrs
{
  key bset.bukrs as Bukrs,
  key bset.belnr as Belnr,
  key bset.gjahr as Gjahr,
  key bset.buzei as Buzei,
  key t001.bukrs as Bukrs1,
      t001.waers as Waers,
      bset.ktosl as Ktosl,
      @Semantics.amount.currencyCode : 'Waers'
      bset.h2ste as H2STE,
      @Semantics.amount.currencyCode : 'Waers'
      bset.kbetr as Kbetr

}

where
     bset.ktosl = 'JIC'
  or bset.ktosl = 'JIS'
  or bset.ktosl = 'JII'
  or bset.ktosl = 'JRC'
  or bset.ktosl = 'JRS'
  or bset.ktosl = 'JRI'
  or bset.ktosl = 'JRU'
*************************************************

@AbapCatalog.viewEnhancementCategory: [#NONE]
@AccessControl.authorizationCheck: #NOT_REQUIRED
@EndUserText.label: 'View for   ZGTPASShead'
@Metadata.ignorePropagatedAnnotations: true
@ObjectModel.usageType:{
    serviceQuality: #X,
    sizeCategory: #S,
    dataClass: #MIXED
}
define view entity zi_gatepasstab_head
  as select from zgatepassheader
{

  key headeruuid                     as Headeruuid,
      gatepassno                     as Gatepassno,
      vendorcode                     as Vendorcode,
      vendoraddress                  as Vendoraddress,
      gatepassdatetime               as Gatepassdatetime,
      lrnumber                       as Lrnumber,
      lrdate                         as Lrdate,
      plant                          as Plant,
      vechiletype                    as Vechiletype,
      vechilecapacity                as Vechilecapacity,
      vechilecnumber                 as Vechilecnumber,
      transporterid                  as Transporterid,
      remarks                        as Remarks,
      invremark                      as Invremark,
      inv_verified                   as InvVerified,
      lorryreciept                   as Lorryreciept,
      is_verified                    as IsVerified,
      packlist                       as Packlist,
      pack_verified                  as PackVerified,
      billofentry                    as Billofentry,
      boe_verified                   as BoeVerified,
      other                          as Other,
      oth_verified                   as OthVerified,
      gatepassdate                   as Gatepassdate,
      withoutpo                      as Withoutpo,
      createdby                      as Createdby,
      createdat                      as Createdat,
      lastchangedby                  as Lastchangedby,
      lastchangedat                  as Lastchangedat,
      local_instance_last_changed_at as LocalInstanceLastChangedAt

}
********************************************************

@AbapCatalog.viewEnhancementCategory: [#NONE]
@AccessControl.authorizationCheck: #NOT_REQUIRED
@EndUserText.label: 'View for   ZGTPASSITEM'
@Metadata.ignorePropagatedAnnotations: true
@ObjectModel.usageType:{
    serviceQuality: #X,
    sizeCategory: #S,
    dataClass: #MIXED
}
define view entity zi_gatepasstab_view
  as select from zgtpassitem
{

  key itemuuid        as Itemuuid,
      headeruuid      as Headeruuid,
      slno            as Slno,
      irnnumber       as Irnnumber,
      invoiceno       as Invoiceno,
      invoicedate     as Invoicedate,
      ponumber        as Ponumber,
      irndate         as Irndate,
      challanno       as Challanno,
      challandate     as Challandate,
      custponumber    as Custponumber,
      ewaybillno      as Ewaybillno,
      ewaybilldate    as Ewaybilldate,
      incoterms       as Incoterms,
      shipfrmloc      as Shipfrmloc,
      odnno           as Odnno,
      grnno           as Grnno,
      created_by      as CreatedBy,
      created_at      as CreatedAt,
      last_changed_by as LastChangedBy,
      last_changed_at as LastChangedAt
}
***************************************************************

@AbapCatalog.viewEnhancementCategory: [#NONE]
@AccessControl.authorizationCheck: #NOT_REQUIRED
@EndUserText.label: 'View Matdoc'
@Metadata.ignorePropagatedAnnotations: true
@ObjectModel.usageType:{
    serviceQuality: #X,
    sizeCategory: #S,
    dataClass: #MIXED
}
define view entity ZI_MATDOC_T2
  as select from matdoc
{
  key key1  as Key1,
  key key2  as Key2,
  key key3  as Key3,
  key key4  as Key4,
  key key5  as Key5,
  key key6  as Key6,
      lfbnr as Lfbnr,
      lfpos as Lfpos,
      budat as Budat,
      meins as Meins,
      mblnr as Mblnr,
      @Semantics.quantity.unitOfMeasure : 'Meins'
      menge as Menge,
      ebeln as Eblen,@AbapCatalog.viewEnhancementCategory: [#NONE]
@AccessControl.authorizationCheck: #NOT_REQUIRED
@EndUserText.label: 'View for purchase register RBKP data'
@Metadata.ignorePropagatedAnnotations: true
@ObjectModel.usageType:{
    serviceQuality: #X,
    sizeCategory: #S,
    dataClass: #MIXED
}
define view entity ZI_PURCHASEREG1
  as select from    I_SupplierInvoice    as rbkp
    left outer join I_PurDocHistory      as ekbe on rbkp.SupplierInvoice = ekbe.MaterialDocument
    left outer join I_PurchasingDocument as ekko on ekbe.PurchasingDocument = ekko.PurchasingDocument
    left outer join I_CalendarMonthText  as T247 on  T247.CalendarMonth = substring(
      cast(
        ekko.CreationDate                as abap.char(
                         8
                       )
      ), 5, 2
    )
                                                 and T247.Language      = $session.system_language
{
  key rbkp.SupplierInvoice                           as belnr,
  key rbkp.FiscalYear                                as gjahr,
  key cast(
           lpad(
             cast( ekbe.MaterialDocumentItem as abap.char(4) ),
             6, '0'
           ) as abap.numc(6)
         )                                           as buzei,
    
      rbkp.InvoicingParty                            as lifnr,
      T247.CalendarMonth                             as Mon_no,
      T247.CalendarMonthName                         as MONTH_NAME,
      ekko.CreationDate,
      rbkp.SupplierInvoiceIDByInvcgParty             as xblnr,
      rbkp.DocumentDate                              as bldat,
      rbkp.PostingDate                               as budat,
      concat( rbkp.SupplierInvoice,rbkp.FiscalYear ) as invoicegjahr

}



      ebelp as Ebelp,
      gjahr
}
************************************************

@AbapCatalog.viewEnhancementCategory: [#NONE]
@AccessControl.authorizationCheck: #NOT_REQUIRED
@EndUserText.label: 'View for purchase register RBKP data'
@Metadata.ignorePropagatedAnnotations: true
@ObjectModel.usageType:{
    serviceQuality: #X,
    sizeCategory: #S,
    dataClass: #MIXED
}
define view entity ZI_PURCHASEREG1
  as select from    I_SupplierInvoice    as rbkp
    left outer join I_PurDocHistory      as ekbe on rbkp.SupplierInvoice = ekbe.MaterialDocument
    left outer join I_PurchasingDocument as ekko on ekbe.PurchasingDocument = ekko.PurchasingDocument
    left outer join I_CalendarMonthText  as T247 on  T247.CalendarMonth = substring(
      cast(
        ekko.CreationDate                as abap.char(
                         8
                       )
      ), 5, 2
    )
                                                 and T247.Language      = $session.system_language
{
  key rbkp.SupplierInvoice                           as belnr,
  key rbkp.FiscalYear                                as gjahr,
  key cast(
           lpad(
             cast( ekbe.MaterialDocumentItem as abap.char(4) ),
             6, '0'
           ) as abap.numc(6)
         )                                           as buzei,
    
      rbkp.InvoicingParty                            as lifnr,
      T247.CalendarMonth                             as Mon_no,
      T247.CalendarMonthName                         as MONTH_NAME,
      ekko.CreationDate,
      rbkp.SupplierInvoiceIDByInvcgParty             as xblnr,
      rbkp.DocumentDate                              as bldat,
      rbkp.PostingDate                               as budat,
      concat( rbkp.SupplierInvoice,rbkp.FiscalYear ) as invoicegjahr

}
***************************************************************************

@AbapCatalog.viewEnhancementCategory: [#NONE]
@AccessControl.authorizationCheck: #NOT_REQUIRED
@EndUserText.label: 'View for purchase register'
@Metadata.ignorePropagatedAnnotations: true
@ObjectModel.usageType:{
    serviceQuality: #X,
    sizeCategory: #S,
    dataClass: #MIXED
}
define view entity ZI_PURCHASEREG2
  as select from    ZI_PURCHASEREG1                as rbkp
  //    left outer join I_Supplier      as lfa1  on rbkp.lifnr = lfa1.Supplier
    left outer join ZI_REG_T2                      as rseg        on  rbkp.belnr = rseg.Belnr
                                                                  and rbkp.buzei = rseg.Buzei
    left outer join ZI_PUR_REG_t2                  as ACDOCA      on  rseg.Belnr = ACDOCA.Acdoca_ref_doc
                                                                  and rseg.Buzei = ACDOCA.awitem

    left outer join I_PurchasingDocumentItem       as ekpo        on  rseg.Ebeln = ekpo.PurchasingDocument
                                                                  and rseg.Ebelp = ekpo.PurchasingDocumentItem

    left outer join I_PurOrdItmPricingElementAPI01 as pricingitem on  rseg.Ebeln                  = pricingitem.PurchaseOrder
                                                                  and rseg.Ebelp                  = pricingitem.PurchaseOrderItem
                                                                  and (
                                                                     pricingitem.ConditionType    = 'PB00'
                                                                     or pricingitem.ConditionType = 'PBXX'
                                                                     or pricingitem.ConditionType = 'P101'
                                                                   )


  //    left outer join I_RegionText    as t005s on  t005s.Region   = lfa1.Region
  //                                             and t005s.Country  = lfa1.Country //'IN'
  //                                             and t005s.Language = $session.system_language
  //    left outer join
{
  key rbkp.belnr,
  key rbkp.gjahr,
      rseg.Werks,
      rseg.Ebeln,
      rseg.Buzei,
      //      lfa1.Supplier,
      //      lfa1.BusinessPartnerName1 as Supname,
      //      lfa1.BusinessPartnerName2 as Veborlegname,
      //      lfa1.Region               as Statecode,
      rseg.Matnr,
      rseg.Lfbnr,
      rseg.Lfpos,
      //      @Semantics.amount.currencyCode: 'DocumentCurrency'
      cast( ekpo.NetPriceAmount as abap.dec(11,3) )                   as NetPriceAmount,
      ekpo.DocumentCurrency,
      pricingitem.ConditionCurrency,
      //      pricingitem.ConditionRateValue,
      cast( pricingitem.ConditionRateValue as abap.dec( 11, 3 ) )     as ConditionRateValue,

      ( $projection.ConditionRateValue * $projection.NetPriceAmount ) as foriegnbaseprice


}
******************************************************

@AbapCatalog.viewEnhancementCategory: [#NONE]
@AccessControl.authorizationCheck: #NOT_REQUIRED
@EndUserText.label: 'View for BSEG data'
@Metadata.ignorePropagatedAnnotations: true
@ObjectModel.usageType:{
    serviceQuality: #X,
    sizeCategory: #S,
    dataClass: #MIXED
}
define view entity ZI_PURCHASEREG3
  as select from    ZI_PURCHASEREG1     as rbkp
    left outer join ZI_PURCHASEREG_BSEG as PURREG_JIC on  rbkp.invoicegjahr = PURREG_JIC.awkey
                                                      and rbkp.gjahr        = PURREG_JIC.gjahr
                                                      and rbkp.buzei        = PURREG_JIC.TXGRP6
                                                      and PURREG_JIC.ktosl  = 'JIC'
                                                      and PURREG_JIC.KOART  = 'S'
  //                                                      and PURREG_JIC.txgrp  = '001'
  //
    left outer join ZI_PURCHASEREG_BSEG as PURREG_JIS on  rbkp.invoicegjahr = PURREG_JIS.awkey
                                                      and rbkp.gjahr        = PURREG_JIS.gjahr
                                                      and PURREG_JIS.ktosl  = 'JIS'
                                                      and rbkp.buzei        = PURREG_JIS.TXGRP6
                                                      and PURREG_JIS.KOART  = 'S'
  //                                                      and PURREG_JIS.txgrp  = '001'

    left outer join ZI_PURCHASEREG_BSEG as PURREG_JII on  rbkp.invoicegjahr = PURREG_JII.awkey
                                                      and PURREG_JII.gjahr  = PURREG_JII.gjahr
                                                      and PURREG_JII.ktosl  = 'JII'
                                                      and rbkp.buzei        = PURREG_JII.TXGRP6
                                                      and PURREG_JII.KOART  = 'S'
  //                                                      and PURREG_JII.txgrp  = '001'

{

              //  key         PURREG_JIC.belnr as jic_belnr,
              //  key         PURREG_JIC.gjahr as jic_gjahr,
              //  key         PURREG_JIC.buzei as jic_buzei,
              //
              //  key         PURREG_JIS.belnr as jis_belnr,
              //  key         PURREG_JIS.gjahr as jis_gjahr,
              //  key         PURREG_JIS.buzei as jis_buzei,
              //
              //  key         PURREG_JII.belnr as jii_belnr,
              //  key         PURREG_JII.gjahr as jii_gjahr,
              //  key         PURREG_JII.buzei as jii_buzei,

  key         rbkp.invoicegjahr,
  key         rbkp.buzei,
              rbkp.budat,
              rbkp.belnr,


              @Semantics.amount.currencyCode : 'waers'
              ////         case
              ////         when PURREG_JIC.ktosl    = 'JIC'
              ////         then PURREG_JIC.wrbtr
              ////         end              as cgst_amt,
              ////         @Semantics.amount.currencyCode : 'waers'
              ////         case
              ////         when PURREG_JIC.ktosl    = 'JIS'
              ////         then PURREG_JIC.wrbtr
              ////         end              as sgst_amt,
              ////         @Semantics.amount.currencyCode : 'waers'
              ////         case
              ////         when PURREG_JIC.ktosl    = 'JII'
              ////         then PURREG_JIC.wrbtr
              ////         end              as igst_amt,

              PURREG_JIC.wrbtr as cgst_amt,
              @Semantics.amount.currencyCode : 'waers'
              PURREG_JIS.wrbtr as sgst_amt,
              @Semantics.amount.currencyCode : 'waers'
              PURREG_JII.wrbtr as Igst_amt,
              //              rbkp.belnr,
              PURREG_JIC.waers,
              PURREG_JIC.ktosl as cgst,
              PURREG_JIS.ktosl as sgst,
              PURREG_JII.ktosl as igst,
              PURREG_JIC.KOART as JIC_KOART,
              PURREG_JIS.KOART as JIS_KOART,
              PURREG_JII.KOART as JII_KOART


}
**********************************************************************

@ObjectModel.query.implementedBy: 'ABAP:ZPURCHASEREGISTER'
@EndUserText.label: 'Custom View entity for MM purchase register'
@UI.headerInfo: {
  typeName: 'Purchase Register',
  typeNamePlural: 'Purchase Register',
  title: {
           type: #STANDARD, value : 'Invoiceno'},
           description: { type: #STANDARD, value: 'Invoiceno'}
         }

define custom entity ZI_PURCHASEREGISTER_CUST
  // with parameters parameter_name : parameter_type
{
      @UI.facet             : [{ id      : 'Connection',
                            purpose : #STANDARD,
                            type    : #IDENTIFICATION_REFERENCE,
                            position: 10,
                            label   : 'Purchase Register Upload'  }]

      @UI                   : { lineItem : [{ position: 10  }] , identification: [{ position: 10  }]}
      @EndUserText.label    : 'Serial Number'
  key SerialNo              : char4;

      @UI                   : { selectionField: [{ position: 20  }] }
      @EndUserText.label    : 'Posting Date'
      @Consumption.filter   : { mandatory: true }
  key budat                 : budat;

      @UI                   : { selectionField: [{ position: 10  }] }
      @EndUserText.label    : 'SAP Invoice NO (MIRO)'
  key belnr                 : belnr_d;

      @UI                   : { selectionField: [{ position: 30  }] }
      @EndUserText.label    : 'Supplier'
  key lifnr                 : lifre;

      //      @UI      : { selectionField: [{ position: 40  }] }
      //      @EndUserText.label         : ''
      //  key lifnr    : lifre;

      @EndUserText.label    : 'Supplier Name'
      @UI                   : { lineItem: [{ position: 10 }], identification: [{ position: 10 }]}
      //    Supname;
      Supname               : name1;
      //

      @EndUserText.label    : 'Plant Code'
      @UI                   : { lineItem: [{ position: 20 }], identification: [{ position: 20 }]}
      plantcode             : werks_d;

      @EndUserText.label    : 'PO No'
      @UI                   : { lineItem: [{ position: 30 }], identification: [{ position: 30 }]}
      POno                  : ebeln;

      @EndUserText.label    : 'PO Date'
      @UI                   : { lineItem: [{ position: 40 }], identification: [{ position: 40 }]}
      Podate                : aedat;

      @EndUserText.label    : 'Month'
      @UI                   : { lineItem: [{ position: 50 }], identification: [{ position: 50 }]}
      Mon_no                : abap.char( 2 );

      @EndUserText.label    : 'Month Desc'
      @UI                   : { lineItem: [{ position: 60 }], identification: [{ position: 60 }]}
      MONTH_NAME            : abap.char( 15 );

      @EndUserText.label    : 'State Code'
      @UI                   : { lineItem: [{ position: 70 }], identification: [{ position: 70 }]}
      Statecode             : regio;

      @EndUserText.label    : 'State'
      @UI                   : { lineItem: [{ position: 80 }], identification: [{ position: 80 }]}
      Description           : maktx;

      @EndUserText.label    : 'GST'
      @UI                   : { lineItem: [{ position: 90 }], identification: [{ position: 90 }]}
      gst                   : abap.char( 20 );

      @EndUserText.label    : 'Vendor Legal Name'
      @UI                   : { lineItem: [{ position: 100 }], identification: [{ position: 100 }]}
      Veborlegname          : name2;

      @EndUserText.label    : 'Supplier Invoice'
      @UI                   : { lineItem: [{ position: 110 }], identification: [{ position: 110 }]}
      Supp_Inv              : xblnr;

      @EndUserText.label    : 'Supplier Invoice Date'
      @UI                   : { lineItem: [{ position: 120 }], identification: [{ position: 120 }]}
      Supp_invdat           : bldat;

      @EndUserText.label    : 'SAP Invoice NO(MIRO)'
      @UI                   : { lineItem: [{ position: 130 }], identification: [{ position: 130 }]}
      //   @Consumption.valueHelpDefinition: [{
      //           entity: {
      //                 name: 'ZI_REG_T2',
      //                 element: 'Belnr'
      //            }
      //          }]
      Sap_inv               : abap.char( 25 );

      @EndUserText.label    : 'Posting Date(MIRO)'
      @UI                   : { lineItem: [{ position: 140 }], identification: [{ position: 140 }] }
      //   @Consumption.valueHelpDefinition: [{
      //           entity: {
      //                 name: 'I_SupplierInvoice',
      //                 element: 'PostingDate'
      //            }
      //          }]
      Postingdat            : budat;
      //
      @EndUserText.label    : 'Container I.D(Document No)'
      @UI                   : { lineItem: [{ position: 150 }], identification: [{ position: 150 }]}
      Contain_id            : abap.char( 20 );

      @EndUserText.label    : 'Gate Entry Number'
      @UI                   : { lineItem: [{ position: 160 }], identification: [{ position: 160 }]}
      gate_entry_no         : abap.char( 20 );

      @EndUserText.label    : 'Gate Entry Date'
      @UI                   : { lineItem: [{ position: 170 }], identification: [{ position: 170 }]}
      Gateentrydat          : abap.char( 20 );

      @EndUserText.label    : 'Item Number'
      @UI                   : { lineItem: [{ position: 180 }], identification: [{ position: 180 }]}
      item_no               : matnr;

      @EndUserText.label    : 'Description'
      @UI                   : { lineItem: [{ position: 190 }], identification: [{ position: 190 }]}
      Mat_des               : maktx;

      @EndUserText.label    : 'GRN Document #'
      @UI                   : { lineItem: [{ position: 200 }], identification: [{ position: 200 }]}
      Grn_doc               : lfbnr;

      @EndUserText.label    : 'GRN Item'
      @UI                   : { lineItem: [{ position: 210 }], identification: [{ position: 210 }]}
      Grn_itm               : lfpos;

      @EndUserText.label    : 'GRN Posting Date #'
      @UI                   : { lineItem: [{ position: 220 }], identification: [{ position: 220 }]}
      postingDate           : budat;

      @EndUserText.label    : 'E-Way Bill #'
      @UI                   : { lineItem: [{ position: 230 }], identification: [{ position: 230 }]}
      ewaybill              : abap.char( 20 );

      @EndUserText.label    : 'E-Way Bill Date'
      @UI                   : { lineItem: [{ position: 240 }], identification: [{ position: 240 }]}
      ewaybilldate          : abap.char( 20 );

      @EndUserText.label    : 'LR #'
      @UI                   : { lineItem: [{ position: 250 }], identification: [{ position: 250 }]}
      Lr_no                 : abap.char( 20 );

      @EndUserText.label    : 'LR Date'
      @UI                   : { lineItem: [{ position: 260 }], identification: [{ position: 260 }]}
      Lr_date               : abap.char( 20 );

      @EndUserText.label    : 'Invoice Document Type(Invoice/Credit Memo/Sub.Debit/credit)'
      @UI                   : { lineItem: [{ position: 270 }], identification: [{ position: 270 }]}
      Inv_doc_typ           : ltext;
      ////
      @EndUserText.label    : 'Object Account(GL Account linked to valuation class in KDS)'
      @UI                   : { lineItem: [{ position: 280 }], identification: [{ position: 280 }]}
      obj_gl                : abap.char( 20 );

      @EndUserText.label    : 'Account Description(GL Account Description)'
      @UI                   : { lineItem: [{ position: 290 }], identification: [{ position: 290 }]}
      ACC_DES               : txt20;

      @EndUserText.label    : 'Unit Of Measurment'
      @UI                   : { lineItem: [{ position: 300 }], identification: [{ position: 300 }]}
      Uom                   : meins;

      @EndUserText.label    : 'HSN/SAC Number'
      @UI                   : { lineItem: [{ position: 310 }], identification: [{ position: 310 }]}
      HSN                   : steuc;

      @EndUserText.label    : 'HSN/SAC Description'
      @UI                   : { lineItem: [{ position: 320 }], identification: [{ position: 320 }]}
      Hsn_des               : text1;


      @EndUserText.label    : 'Foreign Basic Price'
      @UI                   : { lineItem: [{ position: 330 }], identification: [{ position: 330 }]}
      foriegnbaseprice      : abap.unit( 3 );

      @EndUserText.label    : 'For. Currency'
      @UI                   : { lineItem: [{ position: 340 }], identification: [{ position: 340 }]}
      Currency              : waers;

      @EndUserText.label    : 'Foregn Basic Price'
      @UI                   : { lineItem: [{ position: 350 }], identification: [{ position: 350 }]}
      base_price            : abap.char( 15 );

      @EndUserText.label    : 'Exchange Rate'
      @UI                   : { lineItem: [{ position: 360 }], identification: [{ position: 360 }]}
      Exchange_rate         : kurse;

      ItemUnitoFMeasurement : meins;

      @EndUserText.label    : 'Invoice Quantity'
      @UI                   : { lineItem: [{ position: 370 }], identification: [{ position: 370 }]}
      @Semantics.quantity.unitOfMeasure: 'ItemUnitoFMeasurement'
      inv_qty               : menge_d;

      @EndUserText.label    : 'GRN Quantity'
      @UI                   : { lineItem: [{ position: 380 }], identification: [{ position: 380 }]}
      @Semantics.quantity.unitOfMeasure: 'ItemUnitoFMeasurement'
      grnqty                : menge_d;

      @EndUserText.label    : 'Short Quantity'
      @UI                   : { lineItem: [{ position: 390 }], identification: [{ position: 390 }]}
      zerror                : abap.char( 15 );

      @EndUserText.label    : 'Accepted Quantity(Post QA check)'
      @UI                   : { lineItem: [{ position: 400 }], identification: [{ position: 400 }]}
      @Semantics.quantity.unitOfMeasure: 'ItemUnitoFMeasurement'
      acceptedqty           : menge_d;

      @EndUserText.label    : 'Rejected Quantity'
      @UI                   : { lineItem: [{ position: 410 }], identification: [{ position: 410 }]}
      @Semantics.quantity.unitOfMeasure: 'ItemUnitoFMeasurement'
      rejectedqty           : menge_d;

      //      @EndUserText.label  : 'Unit Rate'
      //      @UI                 : { lineItem: [{ position: 420 }], identification: [{ position: 420 }]}
      //      Unit_rate           : netpr;

      @EndUserText.label    : 'Basic Price'
      @UI                   : { lineItem: [{ position: 430 }], identification: [{ position:430 }]}
      BASIC_PRICE           : abap.char( 20 );

      @EndUserText.label    : 'Freight'
      @UI                   : { lineItem: [{ position: 440 }], identification: [{ position: 440 }]}
      fright                : abap.char( 20 );

      @EndUserText.label    : 'Other Basic'
      @UI                   : { lineItem: [{ position: 450 }], identification: [{ position: 450 }]}
      oth_bas               : abap.char( 20 );

      @EndUserText.label    : 'Taxable Amount'
      @UI                   : { lineItem: [{ position: 460 }], identification: [{ position: 460 }]}
      tax_amt               : abap.char( 20 );

      gstval                : konwa;
      gstamt                : waers;

      @EndUserText.label    : 'IGST'
      @UI                   : { lineItem: [{ position: 470 }], identification: [{ position: 400 }]}
      @Semantics.amount.currencyCode: 'gstamt'
      IGST                  : fwste;

      @EndUserText.label    : 'IGST %'
      @UI                   : { lineItem: [{ position: 480 }], identification: [{ position: 400 }]}
      @Semantics.amount.currencyCode: 'gstval'
      IGST_PER              : kbetr_tax;

      @EndUserText.label    : 'CGST'
      @UI                   : { lineItem: [{ position: 490 }], identification: [{ position: 400 }]}
      @Semantics.amount.currencyCode: 'gstamt'
      CGST                  : fwste;

      @EndUserText.label    : 'CGST %'
      @UI                   : { lineItem: [{ position: 500 }], identification: [{ position: 500 }]}
      @Semantics.amount.currencyCode: 'gstval'
      CGST_PER              : kbetr_tax;

      @EndUserText.label    : 'SGST'
      @UI                   : { lineItem: [{ position: 510 }], identification: [{ position: 500 }]}
      @Semantics.amount.currencyCode: 'gstamt'
      SGST                  : fwste;

      @EndUserText.label    : 'SGST %'
      @UI                   : { lineItem: [{ position: 520 }], identification: [{ position: 500 }]}
      @Semantics.amount.currencyCode: 'gstval'
      SGST_PER              : kbetr_tax;

      @EndUserText.label    : 'Gross Total(INR)'
      @UI                   : { lineItem: [{ position: 530 }], identification: [{ position: 530 }]}
      @Semantics.amount.currencyCode: 'gstamt'
      Gross_tot             : rmwwr;

      @EndUserText.label    : 'Freight Provison PO'
      @UI                   : { lineItem: [{ position: 540 }], identification: [{ position: 540 }]}
      FRE_PRO               : abap.char(30 );

      @EndUserText.label    : 'TDS Section'
      @UI                   : { lineItem: [{ position: 550 }], identification: [{ position: 550 }]}
      TDS_sec               : text40;

      @EndUserText.label    : 'Freight Type(Ex-works & our works)INCO Terms'
      @UI                   : { lineItem: [{ position: 560 }], identification: [{ position: 560 }]}
      inco_term             : abap.char( 50 );

      @EndUserText.label    : 'Payment Terms'
      @UI                   : { lineItem: [{ position: 570 }], identification: [{ position: 570 }]}
      Payment_terms         : abap.char( 20 );

      @EndUserText.label    : 'Industry Class(Micro/Small/Medium enterprise)'
      @UI                   : { lineItem: [{ position: 580 }], identification: [{ position: 580 }]}
      industry_class        : mindk;
      //
      @EndUserText.label    : 'Asset Number'
      @UI                   : { lineItem: [{ position: 590 }], identification: [{ position: 590 }]}
      Asst_no               : abap.char( 15 );

      @EndUserText.label    : 'Purchase Group'
      @UI                   : { lineItem: [{ position: 600 }], identification: [{ position: 600 }]}
      Purchase_grp          : ekgrp;

      @EndUserText.label    : 'Purchase Group Description'
      @UI                   : { lineItem: [{ position: 610 }], identification: [{ position: 620 }]}
      Purchase_grpdes       : eknam;

      @EndUserText.label    : 'Vendor Country Name'
      @UI                   : { lineItem: [{ position: 620 }], identification: [{ position: 620 }]}
      Ven_cuntryname        : landx;


      @EndUserText.label    : 'Whether Goods / Service'
      @UI                   : { lineItem: [{ position: 630 }], identification: [{ position: 630 }]}
      Whethergoodsservice   : abap.char( 5 );


      @EndUserText.label    : 'Port Code'
      @UI                   : { lineItem: [{ position: 640 }], identification: [{ position: 640 }]}
      port_des              : abap.char( 20 );


      @EndUserText.label    : 'Bill of Entry No.'
      @UI                   : { lineItem: [{ position: 650 }], identification: [{ position: 650 }]}
      Billofentry           : xblnr;


      @EndUserText.label    : 'Bill of Entry Date'
      @UI                   : { lineItem: [{ position: 660 }], identification: [{ position: 660 }]}
      Billentrydat          : bldat;


      @EndUserText.label    : 'E-Invoice IRN No'
      @UI                   : { lineItem: [{ position: 670 }], identification: [{ position: 670 }]}
      Eirn_no               : abap.char( 20 );
      //
      @EndUserText.label    : 'Original Invoice number against Supplier Credit Note/Debit Note'
      @UI                   : { lineItem: [{ position: 680 }], identification: [{ position: 680 }]}
      Org_inv               : xblnr;


      @EndUserText.label    : 'Original Invoice Date against Supplier Credit Note/Debit Note'
      @UI                   : { lineItem: [{ position: 690 }], identification: [{ position: 690 }]}
      Org_dat               : bldat;

      //
      @EndUserText.label    : 'Cross Reference Document # for GRN Cancelled/ Reversed'
      @UI                   : { lineItem: [{ position: 700 }], identification: [{ position: 700 }]}
      Cross_ref             : buzei;

      @EndUserText.label    : 'Cross Reference Document # for IR Reversed'
      @UI                   : { lineItem: [{ position: 710 }], identification: [{ position: 710 }]}
      irreversed            : stblg;

      @EndUserText.label    : 'GST Eligibility'
      @UI                   : { lineItem: [{ position: 720 }], identification: [{ position: 720 }]}
      gst_elg               : abap.char( 15 );

      @EndUserText.label    : 'Vendor GST Status (regular/Com/Exm.)'
      @UI                   : { lineItem: [{ position: 730 }], identification: [{ position: 730 }]}
      vendor_gst            : abap.char( 25 );

      @EndUserText.label    : 'Is this a Nil Rated/Exempt/NonGST/item?'
      @UI                   : { lineItem: [{ position: 730 }], identification: [{ position: 730 }]}
      NonGST_item           : taxib;

      @EndUserText.label    : 'Is Reverse Charge Applicable'
      @UI                   : { lineItem: [{ position: 740 }], identification: [{ position: 740 }]}
      isreversecharge       : abap.char( 5 );

      @EndUserText.label    : 'Weather the supplier is a composition dealer'
      @UI                   : { lineItem: [{ position: 750 }], identification: [{ position: 750 }]}
      weather_supplier      : abap.char( 5 );

      @EndUserText.label    : 'Place of Supply'
      @UI                   : { lineItem: [{ position: 760 }], identification: [{ position: 760 }]}
      CityName              : ort01;


}
*******************************************************

@AbapCatalog.viewEnhancementCategory: [#NONE]
@AccessControl.authorizationCheck: #NOT_REQUIRED
@EndUserText.label: 'second view for purchase register'
@Metadata.ignorePropagatedAnnotations: true
@ObjectModel.usageType:{
    serviceQuality: #X,
    sizeCategory: #S,
    dataClass: #MIXED
}
define view entity ZI_PURCHASEREG_BSEG
  as select from I_OperationalAcctgDocItem as bseg
  ////    left outer join ZI_PURCHASEREG1 as PURREG_JIC on  bseg.awkey = PURREG_JIC.invoicegjahr
  ////                                                  and bseg.GJAHR = PURREG_JIC.gjahr
  ////                                                  and bseg.ktosl = 'JIC'
  ////                                                  AND bseg.txgrp = '001'
  ////    left outer join ZI_PURCHASEREG1 as PURREG_JIS on  bseg.awkey = PURREG_JIS.invoicegjahr
  ////                                                  and bseg.GJAHR = PURREG_JIS.gjahr
  ////                                                  and bseg.ktosl = 'JIS'
  ////                                                  AND bseg.txgrp = '001'
  ////    left outer join ZI_PURCHASEREG1 as PURREG_JII on  bseg.awkey = PURREG_JII.invoicegjahr
  ////                                                  and bseg.GJAHR = PURREG_JII.gjahr
  ////                                                  and bseg.ktosl = 'JIS'
  ////                                                  AND bseg.txgrp = '001'
{
  key bseg.AccountingDocument           as belnr,
  key bseg.FiscalYear                   as gjahr,
  key bseg.AccountingDocumentItem       as buzei,
      bseg.OriginalReferenceDocument    as awkey,
      @Semantics.amount.currencyCode : 'waers'
      bseg.AmountInTransactionCurrency  as wrbtr,
      bseg.TransactionCurrency          as waers,
      bseg.TransactionTypeDetermination as ktosl,
      bseg.TaxItemGroup                 as txgrp,
      cast(
          lpad(
            cast( bseg.TaxItemGroup as abap.char(4) ),
            6, '0'
          ) as abap.numc(6)
        )                               as TXGRP6,
      bseg.FinancialAccountType         as KOART
}
*****************************************************************************

@ObjectModel.query.implementedBy: 'ABAP:ZPURCHASEREGISTER'
@EndUserText.label: 'Custom View entity for MM purchase reg'
@UI.headerInfo: {
  typeName: 'Purchase Register',
  typeNamePlural: 'Purchase Register',
  title: {
           type: #STANDARD, value : 'sap_inv'},
           description: { type: #STANDARD, value: 'sap_inv'}
         }
define custom entity ZI_PURCHASEREG_CUSTOM
  // with parameters parameter_name : parameter_type
{
      @UI.facet             : [{ id     : 'Connection',
                                purpose : #STANDARD,
                                type    : #IDENTIFICATION_REFERENCE,
                                position: 10,
                                label   : 'Purchase Register'  }]

      //      @UI                   : { lineItem : [{ position: 05  }] , identification: [{ position: 10  }]}
      @UI                   : { lineItem : [{ position: 05  }] }
      @EndUserText.label    : 'Serial Number'
      @UI.hidden            : true
  key SerialNo              : char4;

      @UI                   : { selectionField: [{ position: 10  }] }
      @EndUserText.label    : 'SAP Invoice NO (MIRO)'
  key belnr                 : belnr_d;
      @UI                   : { lineItem : [{ position: 20  }], selectionField: [{ position: 30  }] }
      @EndUserText.label    : 'Supplier'
      @Consumption.valueHelpDefinition: [{
           entity           : {
                 name       : 'I_Supplier_VH',
                 element    : 'Supplier'
            }
          }]
  key lifnr                 : lifre;

      @UI                   : { selectionField: [{ position: 20  }] }
      @EndUserText.label    : 'Posting Date'
      @Consumption.filter   : { selectionType : #INTERVAL, multipleSelections : false}
      @Consumption.filter   : { mandatory: true }
  key budat                 : budat;

      @EndUserText.label    : 'Supplier Name'
      @UI                   : { lineItem: [{ position: 30 }], identification: [{ position: 10 }]}
      //    Supname;
      Supname               : name1;
      @EndUserText.label    : 'Plant Code'
      @UI                   : { lineItem: [{ position: 40 }], identification: [{ position: 20 }]}
      plantcode             : werks_d;

      @EndUserText.label    : 'PO No'
      @UI                   : { lineItem: [{ position: 50 }], identification: [{ position: 30 }]}
      POno                  : ebeln;

      @EndUserText.label    : 'PO Date'
      @UI                   : { lineItem: [{ position: 60 }], identification: [{ position: 40 }]}
      Podate                : aedat;


      @EndUserText.label    : 'PO Document Type'
      @UI                   : { lineItem: [{ position: 65 }], identification: [{ position: 45 }]}
      Podoctype             : batxt; // ++ by Saiteja on 10.12.2025

      //      @EndUserText.label    : 'Supplier Invoice'
      //      @UI       : { lineItem: [{ position: 70 }], identification: [{ position: 70 }]}
      //      Supp_Inv  : xblnr;
      //

      @EndUserText.label    : 'Month'
      @UI                   : { lineItem: [{ position: 50 }], identification: [{ position: 50 }]}
      Mon_no                : abap.char( 2 );

      @EndUserText.label    : 'Month Desc'
      @UI                   : { lineItem: [{ position: 60 }], identification: [{ position: 60 }]}
      MONTH_NAME            : abap.char( 15 );

      @EndUserText.label    : 'State Code'
      @UI                   : { lineItem: [{ position: 70 }], identification: [{ position: 70 }]}
      Statecode             : regio;

      @EndUserText.label    : 'State'
      @UI                   : { lineItem: [{ position: 80 }], identification: [{ position: 80 }]}
      Description           : maktx;
      ////
      @EndUserText.label    : 'GST'
      @UI                   : { lineItem: [{ position: 90 }], identification: [{ position: 90 }]}
      gst                   : abap.char( 20 );

      @EndUserText.label    : 'Vendor Legal Name'
      @UI                   : { lineItem: [{ position: 100 }], identification: [{ position: 100 }]}
      Veborlegname          : name2;

      @EndUserText.label    : 'Supplier Invoice'
      @UI                   : { lineItem: [{ position: 110 }], identification: [{ position: 110 }]}
      Supp_Inv              : xblnr;

      @EndUserText.label    : 'Supplier Invoice Date'
      @UI                   : { lineItem: [{ position: 120 }], identification: [{ position: 120 }]}
      Supp_invdat           : bldat;
      ////
      @EndUserText.label    : 'SAP Invoice NO(MIRO)'
      @UI                   : { lineItem: [{ position: 130 }], identification: [{ position: 130 }]}
      //   @Consumption.valueHelpDefinition: [{
      //           entity: {
      //                 name: 'ZI_REG_T2',
      //                 element: 'Belnr'
      //            }
      //          }]
      Sap_inv               : belnr_d;

      @EndUserText.label    : 'Posting Date(MIRO)'
      @UI                   : { lineItem: [{ position: 140 }], identification: [{ position: 140 }] }
      //   @Consumption.valueHelpDefinition: [{
      //           entity: {
      //                 name: 'I_SupplierInvoice',
      //                 element: 'PostingDate'
      //            }
      //          }]
      Postingdat            : budat;
      ////      //
      @EndUserText.label    : 'Container I.D(Document No)'
      @UI                   : { lineItem: [{ position: 150 }], identification: [{ position: 150 }]}
      Contain_id            : abap.char( 20 );
      ////
      @EndUserText.label    : 'Gate Entry Number'
      @UI                   : { lineItem: [{ position: 160 }], identification: [{ position: 160 }]}
      gate_entry_no         : abap.char( 20 );
      ////
      @EndUserText.label    : 'Gate Entry Date'
      @UI                   : { lineItem: [{ position: 170 }], identification: [{ position: 170 }]}
      Gateentrydat          : abp_creation_tstmpl;
      ////
      @EndUserText.label    : 'Item Number'
      @UI                   : { lineItem: [{ position: 180 }], identification: [{ position: 180 }]}
      item_no               : matnr;
      ////
      @EndUserText.label    : 'Description'
      @UI                   : { lineItem: [{ position: 190 }], identification: [{ position: 190 }]}
      Mat_des               : maktx;

      @EndUserText.label    : 'Material Type'
      @UI                   : { lineItem: [{ position: 195 }], identification: [{ position: 195 }]}
      Materialtype          : mtbez; // ++ by Saiteja on 10.12.2025

      @EndUserText.label    : 'GRN Document #'
      @UI                   : { lineItem: [{ position: 200 }], identification: [{ position: 200 }]}
      Grn_doc               : lfbnr;
      ////
      @EndUserText.label    : 'GRN Item'
      @UI                   : { lineItem: [{ position: 210 }], identification: [{ position: 210 }]}
      Grn_itm               : lfpos;
      ////
      @EndUserText.label    : 'GRN Posting Date #'
      @UI                   : { lineItem: [{ position: 220 }], identification: [{ position: 220 }]}
      postingDate           : budat;

      @EndUserText.label    : 'E-Way Bill #'
      @UI                   : { lineItem: [{ position: 230 }], identification: [{ position: 230 }]}
      ewaybill              : abap.char( 20 );

      @EndUserText.label    : 'E-Way Bill Date'
      @UI                   : { lineItem: [{ position: 240 }], identification: [{ position: 240 }]}
      ewaybilldate          : abap.dats;

      @EndUserText.label    : 'LR #'
      @UI                   : { lineItem: [{ position: 250 }], identification: [{ position: 250 }]}
      Lr_no                 : abap.char( 20 );

      @EndUserText.label    : 'LR Date'
      @UI                   : { lineItem: [{ position: 260 }], identification: [{ position: 260 }]}
      Lr_date               : abap.dats;
      ////
      @EndUserText.label    : 'Invoice Document Type'
      @UI                   : { lineItem: [{ position: 270 }], identification: [{ position: 270 }]}
      Inv_doc_typ           : ltext;
      ////
      @EndUserText.label    : 'Object Account'
      @UI                   : { lineItem: [{ position: 280 }], identification: [{ position: 280 }]}
      obj_gl                : abap.char( 20 );

      ////
      @EndUserText.label    : 'Account Description(GL A/c Description)'
      @UI                   : { lineItem: [{ position: 290 }], identification: [{ position: 290 }]}
      ACC_DES               : txt20;

      @EndUserText.label    : 'Unit Of Measurment'
      @UI                   : { lineItem: [{ position: 300 }], identification: [{ position: 300 }]}
      Uom                   : meins;
      ////
      @EndUserText.label    : 'HSN/SAC Number'
      @UI                   : { lineItem: [{ position: 310 }], identification: [{ position: 310 }]}
      HSN                   : steuc;

      @EndUserText.label    : 'HSN/SAC Description'
      @UI                   : { lineItem: [{ position: 320 }], identification: [{ position: 320 }]}
      Hsn_des               : text1;


      //      @EndUserText.label    : 'Foreign Basic Price'
      //      @UI                   : { lineItem: [{ position: 330 }], identification: [{ position: 330 }]}
      //      foriegnbaseprice      : abap.unit( 3 );
      ////
      @EndUserText.label    : 'For. Currency'
      @UI                   : { lineItem: [{ position: 340 }], identification: [{ position: 340 }]}
      ForCurrency           : waers;

      @EndUserText.label    : 'Foreign Basic Price'
      @UI                   : { lineItem: [{ position: 350 }], identification: [{ position: 350 }]}
      Fbase_price           : abap.char( 15,2 );
      //
      @EndUserText.label    : 'Exchange Rate'
      @UI                   : { lineItem: [{ position: 360 }], identification: [{ position: 360 }]}
      Exchange_rate         : abap.char( 9, 5 );

      ItemUnitoFMeasurement : meins;

      @EndUserText.label    : 'Invoice Quantity'
      @UI                   : { lineItem: [{ position: 370 }], identification: [{ position: 370 }]}
      @Semantics.quantity.unitOfMeasure: 'ItemUnitoFMeasurement'
      inv_qty               : menge_d;
      ////
      @EndUserText.label    : 'GRN Quantity'
      @UI                   : { lineItem: [{ position: 380 }], identification: [{ position: 380 }]}
      @Semantics.quantity.unitOfMeasure: 'ItemUnitoFMeasurement'
      grnqty                : menge_d;

      @EndUserText.label    : 'Short Quantity'
      @UI                   : { lineItem: [{ position: 390 }], identification: [{ position: 390 }]}
      zerror                : abap.char( 15 );

      @EndUserText.label    : 'Accepted Quantity(Post QA check)'
      @UI                   : { lineItem: [{ position: 400 }], identification: [{ position: 400 }]}
      @Semantics.quantity.unitOfMeasure: 'ItemUnitoFMeasurement'
      acceptedqty           : menge_d;

      @EndUserText.label    : 'Rejected Quantity'
      @UI                   : { lineItem: [{ position: 410 }], identification: [{ position: 410 }]}
      @Semantics.quantity.unitOfMeasure: 'ItemUnitoFMeasurement'
      rejectedqty           : menge_d;

      @EndUserText.label    : 'Unit Rate'
      @UI                   : { lineItem: [{ position: 420 }], identification: [{ position: 420 }]}
      //            @Semantics.currencyCode: true.
      Unit_rate             : abap.dec( 11 , 2 );

      @EndUserText.label    : 'Basic Price'
      @UI                   : { lineItem: [{ position: 430 }], identification: [{ position:430 }]}
      BASIC_PRICE           : abap.char( 20 );

      @EndUserText.label    : 'Freight'
      @UI                   : { lineItem: [{ position: 440 }], identification: [{ position: 440 }]}
      fright                : abap.char( 20 );

      @EndUserText.label    : 'Other Basic'
      @UI                   : { lineItem: [{ position: 450 }], identification: [{ position: 450 }]}
      oth_bas               : abap.char( 20 );
      //
      @EndUserText.label    : 'Taxable Amount'
      @UI                   : { lineItem: [{ position: 460 }], identification: [{ position: 460 }]}
      tax_amt               : abap.char( 20 );
      //
      //            gstval                : konwa;
      //            gstamt                : waers;

      @EndUserText.label    : 'IGST'
      @UI                   : { lineItem: [{ position: 470 }], identification: [{ position: 400 }]}
      //            @Semantics.amount.currencyCode: 'gstamt'
      IGST                  : abap.char( 23, 3 );
      ////
      @EndUserText.label    : 'IGST %'
      @UI                   : { lineItem: [{ position: 480 }], identification: [{ position: 400 }]}
      //            @Semantics.amount.currencyCode: 'gstval'
      IGST_PER              : abap.char( 23, 3 );
      ////
      @EndUserText.label    : 'CGST'
      @UI                   : { lineItem: [{ position: 490 }], identification: [{ position: 400 }]}
      //            @Semantics.amount.currencyCode: 'gstamt'
      CGST                  : abap.char( 23, 3 );
      ////
      @EndUserText.label    : 'CGST %'
      @UI                   : { lineItem: [{ position: 500 }], identification: [{ position: 500 }]}
      //            @Semantics.amount.currencyCode: 'gstval'
      CGST_PER              : abap.char( 23, 3 );
      ////
      @EndUserText.label    : 'SGST'
      @UI                   : { lineItem: [{ position: 510 }], identification: [{ position: 500 }]}
      //            @Semantics.amount.currencyCode: 'gstamt'
      SGST                  : abap.char( 23, 3 );
      ////
      @EndUserText.label    : 'SGST %'
      @UI                   : { lineItem: [{ position: 520 }], identification: [{ position: 500 }]}
      //            @Semantics.amount.currencyCode: 'gstval'
      SGST_PER              : abap.char( 23, 3 );
      ////
      @EndUserText.label    : 'Gross Total(INR)'
      @UI                   : { lineItem: [{ position: 530 }], identification: [{ position: 530 }]}
      //            @Semantics.amount.currencyCode: 'gstamt'
      Gross_tot             : abap.dec( 13, 3 );
      ////
      @EndUserText.label    : 'Freight Provison PO'
      @UI                   : { lineItem: [{ position: 540 }], identification: [{ position: 540 }]}
      FRE_PRO               : abap.char(30 );
      ////
      @EndUserText.label    : 'TDS Section'
      @UI                   : { lineItem: [{ position: 550 }], identification: [{ position: 550 }]}
      TDS_sec               : text40;
      ////
      @EndUserText.label    : 'Freight Type INCO Terms'
      @UI                   : { lineItem: [{ position: 560 }], identification: [{ position: 560 }]}
      inco_term             : abap.char( 50 );
      ////
      @EndUserText.label    : 'Payment Terms'
      @UI                   : { lineItem: [{ position: 570 }], identification: [{ position: 570 }]}
      Payment_terms         : abap.char( 20 );
      ////
      @EndUserText.label    : 'Industry Class'
      @UI                   : { lineItem: [{ position: 580 }], identification: [{ position: 580 }]}
      industry_class        : mindk;
      ////      //
      @EndUserText.label    : 'Asset Number'
      @UI                   : { lineItem: [{ position: 590 }], identification: [{ position: 590 }]}
      Asst_no               : abap.char( 15 );
      ////
      @EndUserText.label    : 'Purchase Group'
      @UI                   : { lineItem: [{ position: 600 }], identification: [{ position: 600 }]}
      Purchase_grp          : ekgrp;

      @EndUserText.label    : 'Purchase Group Description'
      @UI                   : { lineItem: [{ position: 610 }], identification: [{ position: 620 }]}
      Purchase_grpdes       : eknam;
      ////
      @EndUserText.label    : 'Vendor Country Name'
      @UI                   : { lineItem: [{ position: 620 }], identification: [{ position: 620 }]}
      Ven_cuntryname        : landx;

      ////
      @EndUserText.label    : 'Whether Goods / Service'
      @UI                   : { lineItem: [{ position: 630 }], identification: [{ position: 630 }]}
      Whethergoodsservice   : abap.char( 20 );
      ////
      ////
      @EndUserText.label    : 'Port Code'
      @UI                   : { lineItem: [{ position: 640 }], identification: [{ position: 640 }]}
      port_des              : abap.char( 20 );
      ////
      ////
      @EndUserText.label    : 'Bill of Entry No.'
      @UI                   : { lineItem: [{ position: 650 }], identification: [{ position: 650 }]}
      Billofentry           : xblnr;
      ////
      ////
      @EndUserText.label    : 'Bill of Entry Date'
      @UI                   : { lineItem: [{ position: 660 }], identification: [{ position: 660 }]}
      Billentrydat          : bldat;
      ////
      ////
      @EndUserText.label    : 'E-Invoice IRN No'
      @UI                   : { lineItem: [{ position: 670 }], identification: [{ position: 670 }]}
      Eirn_no               : abap.char( 20 );
      //
      @EndUserText.label    : 'Original Invoice number against Supplier Credit Note/Debit Note'
      @UI                   : { lineItem: [{ position: 680 }], identification: [{ position: 680 }]}
      Org_inv               : xblnr;
      ////
      ////
      @EndUserText.label    : 'Original Invoice Date against Supplier Credit Note/Debit Note'
      @UI                   : { lineItem: [{ position: 690 }], identification: [{ position: 690 }]}
      Org_dat               : bldat;
      ////
      ////      //
      @EndUserText.label    : 'Cross Reference Document # for GRN Cancelled/ Reversed'
      @UI                   : { lineItem: [{ position: 700 }], identification: [{ position: 700 }]}
      Cross_ref             : buzei;

      @EndUserText.label    : 'Cross Reference Document # for IR Reversed'
      @UI                   : { lineItem: [{ position: 710 }], identification: [{ position: 710 }]}
      irreversed            : stblg;
      ////
      @EndUserText.label    : 'GST Eligibility'
      @UI                   : { lineItem: [{ position: 720 }], identification: [{ position: 720 }]}
      gst_elg               : abap.char( 15 );
      ////
      @EndUserText.label    : 'Vendor GST Status (regular/Com/Exm.)'
      @UI                   : { lineItem: [{ position: 730 }], identification: [{ position: 730 }]}
      vendor_gst            : abap.char( 25 );
      ////
      @EndUserText.label    : 'Is this a Nil Rated/Exempt/NonGST/item?'
      @UI                   : { lineItem: [{ position: 730 }], identification: [{ position: 730 }]}
      NonGST_item           : taxib;
      ////
      @EndUserText.label    : 'Is Reverse Charge Applicable'
      @UI                   : { lineItem: [{ position: 740 }], identification: [{ position: 740 }]}
      isreversecharge       : abap.char( 5 );
      ////
      @EndUserText.label    : 'Weather the supplier is a composition dealer'
      @UI                   : { lineItem: [{ position: 750 }], identification: [{ position: 750 }]}
      weather_supplier      : abap.char( 20 );
      ////
      @EndUserText.label    : 'Place of Supply'
      @UI                   : { lineItem: [{ position: 760 }], identification: [{ position: 760 }]}
      CityName              : ort01;
      
      @EndUserText.label    : 'Assessable Value'
      @UI                   : { lineItem: [{ position: 770 }], identification: [{ position: 770 }]}
      AssesableVal          : abap.dec( 13, 3 ); // ++ by Saiteja on 10.12.2025



}
*********************************************************************


@AbapCatalog.viewEnhancementCategory: [#NONE]
@AccessControl.authorizationCheck: #NOT_REQUIRED
@EndUserText.label: 'Purchase Register 1'
@Metadata.ignorePropagatedAnnotations: true
@ObjectModel.usageType:{
    serviceQuality: #X,
    sizeCategory: #S,
    dataClass: #MIXED
}
define view entity ZI_PUR_REG1_t2
  //  as select from    I_JournalEntryItem         as Acdoca
  as select distinct from ZI_PUR_REG_t2              as Acdoca
  //    inner join      I_Supplier                 as lfa1         on lfa1.Supplier = Acdoca.Supplier
    left outer join       I_Businesspartnertaxnumber as DFKKBPTAXNUM on  DFKKBPTAXNUM.BusinessPartner = Acdoca.Supplier_no
                                                                     and DFKKBPTAXNUM.BPTaxType       = 'IN3'
    left outer join       I_MaterialDescription      as makt         on makt.Material = Acdoca.acdoca_Material
    left outer join       I_MaterialDocumentHeader   as matdoc_hed   on matdoc_hed.MaterialDocument = Acdoca.acdoca_AccountingDocument
    left outer join       I_MaterialDocumentItem     as matdoc       on  matdoc.MaterialDocument  = Acdoca.acdoca_AccountingDocument
                                                                     and matdoc.GoodsMovementType = '101'
    left outer join       ZI_INCOMINGINVOICE         as rseg         on rseg.Lfbnr = matdoc.MaterialDocument

{

  key Acdoca.SourceLedger,
  key Acdoca.CompanyCode,
  key Acdoca.FiscalYear,
  key Acdoca.AccountingDocument,
  key Acdoca.LedgerGLLineItem,
      Acdoca.Supplier_no           as Supplier_no,
      Acdoca.Suppliername          as Suppliername,
      Acdoca.Plant                 as Plant,
      Acdoca.Pono                  as Pono,
      Acdoca.Pono_item             as Pono_item,
      Acdoca.Podate                as Podate,
      Acdoca.Mon_no                as Mon_no,
      Acdoca.MONTH_NAME            as MONTH_NAME,
      Acdoca.region                as region,
      Acdoca.Description           as Description,
      Acdoca.Ven_leg_name          as Ven_leg_name,
      Acdoca.acdoca_Material       as acdoca_Material,
      Acdoca.AccountingDocument    as acdoca_AccountingDocument,
      Acdoca.Sup_inv               as Sup_inv,
      Acdoca.Sup_invdat            as Sup_invdat,
      Acdoca.sap_inv               as sap_inv,
      Acdoca.Post_dat              as Post_dat,
      Acdoca.acdoca_Material       as item_no,
      Acdoca.Inv_doc_type          as Inv_doc_type,
      Acdoca.acdoca_valu_area      as acdoca_valu_area,
      Acdoca.Acdoca_ref_doc        as Acdoca_ref_doc,



      //   key Acdoca.SourceLedger,
      //  key Acdoca.CompanyCode,
      //  key Acdoca.FiscalYear,
      //  key Acdoca.AccountingDocument,
      //  key Acdoca.LedgerGLLineItem,
      //  key Acdoca.Ledger,
      //       Acdoca.Supplier_no           as Supplier_no,
      //      lfa1.SupplierName             as Suppliername,
      DFKKBPTAXNUM.BPTaxNumber     as gst,
      matdoc_hed.ReferenceDocument as gate_entry_no,
      matdoc_hed.DocumentDate      as gate_entry_date,
      //      lfa1.BusinessPartnerName2     as Ven_leg_name,
      //      Acdoca.ReferenceDocument      as Sup_inv,
      //      Acdoca.DocumentDate           as Sup_invdat,
      //      Acdoca.AccountingDocument     as sap_inv,
      //      Acdoca.PostingDate            as Post_dat,
      //      Acdoca.Material               as item_no,
      makt.MaterialDescription     as Item_des,
      rseg.Lfbnr                   as Grn_Document, //confirm once
      matdoc.DocumentDate          as Grn_Post_date,
      matdoc.MaterialBaseUnit      as unit_om,
      @Semantics.quantity.unitOfMeasure: 'MaterialBaseUnit'
      rseg.Menge                   as inv_qty,
      matdoc.MaterialBaseUnit      as MaterialBaseUnit, // dummy
      @Semantics.quantity.unitOfMeasure: 'MaterialBaseUnit'
      matdoc.QuantityInBaseUnit    as Grn_Qty,
      rseg.Shkzg                   as short_qty,
      rseg.waers    as currency
      //                 as grn_qty

      //      matdoc.EntryUnit              as Unit_of_mea,
      //      @Semantics.quantity.unitOfMeasure: 'MaterialBaseUnit'
      //      matdoc.QuantityInBaseUnit     as Grn_Qty,
      //      matdoc.MaterialBaseUnit       as MaterialBaseUnit // dummy

}
******************************************************************

@AbapCatalog.viewEnhancementCategory: [#NONE]
@AccessControl.authorizationCheck: #NOT_REQUIRED
@EndUserText.label: 'Purchase Register 2'
@Metadata.ignorePropagatedAnnotations: true
@ObjectModel.usageType:{
    serviceQuality: #X,
    sizeCategory: #S,
    dataClass: #MIXED
}
define view entity ZI_PUR_REG2_t2
  as select distinct from ZI_PUR_REG1_t2            as Acdoca
  //    inner join      I_Supplier                as lfa1  on lfa1.Supplier = Acdoca.Supplier
    left outer join     I_ProductValuation        as mbew  on  mbew.Product       = Acdoca.acdoca_Material
                                                             and mbew.ValuationArea = Acdoca.acdoca_valu_area
                                                            
    left outer  join       ZI_T030_t2                as t030  on t030.bklas = mbew.ValuationClass
                                                       and t030.ktopl = 'RSBO'
                                                       and t030.ktosl = 'WRX'
     left outer  join         I_GLAccountText           as SKAT  on  SKAT.GLAccount = t030.konts
                                                             and SKAT.Language  = $session.system_language
   left outer  join         I_ProductPlantBasic       as marc  on  marc.Product = Acdoca.acdoca_Material
                                                             and marc.Plant   = Acdoca.Plant
    left outer  join        I_AE_CnsmpnTaxCtrlCodeTxt as T604N on T604N.ConsumptionTaxCtrlCode = marc.ConsumptionTaxCtrlCode
{



  key Acdoca.SourceLedger,
  key Acdoca.CompanyCode,
  key Acdoca.FiscalYear,
  key Acdoca.AccountingDocument,
  key Acdoca.LedgerGLLineItem,
      Acdoca.Supplier_no          as Supplier_no,
      Acdoca.Suppliername         as Suppliername,
      Acdoca.Plant                as Plant,
      Acdoca.Pono                 as Pono,
      Acdoca.Pono_item            as Pono_item,
      Acdoca.Podate               as Podate,
      Acdoca.Mon_no               as Mon_no,
      Acdoca.MONTH_NAME           as MONTH_NAME,
      Acdoca.region               as region,
      Acdoca.Description          as Description,
      Acdoca.Ven_leg_name         as Ven_leg_name,
      Acdoca.acdoca_Material      as acdoca_Material,
      Acdoca.AccountingDocument   as acdoca_AccountingDocument,
      Acdoca.Sup_inv              as Sup_inv,
      Acdoca.Sup_invdat           as Sup_invdat,
      Acdoca.sap_inv              as sap_inv,
      Acdoca.Post_dat             as Post_dat,
      Acdoca.acdoca_Material      as item_no,
      Acdoca.Inv_doc_type         as Inv_doc_type,
      Acdoca.acdoca_valu_area     as acdoca_valu_area,
      Acdoca.Acdoca_ref_doc       as Acdoca_ref_doc,
      Acdoca.currency as currency,



      //   key Acdoca.SourceLedger,
      //  key Acdoca.CompanyCode,
      //  key Acdoca.FiscalYear,
      //  key Acdoca.AccountingDocument,
      //  key Acdoca.LedgerGLLineItem,
      //  key Acdoca.Ledger,
      //       Acdoca.Supplier_no           as Supplier_no,
      //      lfa1.SupplierName             as Suppliername,
      Acdoca.gst                  as gst,
      Acdoca.gate_entry_no        as gate_entry_no,
      Acdoca.gate_entry_date      as gate_entry_date,
      //      lfa1.BusinessPartnerName2     as Ven_leg_name,
      //      Acdoca.ReferenceDocument      as Sup_inv,
      //      Acdoca.DocumentDate           as Sup_invdat,
      //      Acdoca.AccountingDocument     as sap_inv,
      //      Acdoca.PostingDate            as Post_dat,
      //      Acdoca.Material               as item_no,
      Acdoca.Item_des             as Item_des,
      Acdoca.Grn_Document         as Grn_Document, //confirm once
      Acdoca.Grn_Post_date        as Grn_Post_date,
      Acdoca.unit_om              as unit_om,
      @Semantics.quantity.unitOfMeasure: 'MaterialBaseUnit'
      Acdoca.inv_qty              as inv_qty,
      Acdoca.MaterialBaseUnit     as MaterialBaseUnit, // dummy
      @Semantics.quantity.unitOfMeasure: 'MaterialBaseUnit'
      Acdoca.Grn_Qty              as Grn_Qty,
      Acdoca.short_qty            as short_qty,











      //   key Acdoca.SourceLedger,
      //  key Acdoca.CompanyCode,
      //  key Acdoca.FiscalYear,
      //  key Acdoca.AccountingDocument,
      //  key Acdoca.LedgerGLLineItem,
      //  key Acdoca.Ledger,
      //       Acdoca.Supplier           as Supplier_no2,
      //      lfa1.SupplierName           as Suppliername,
   
      t030.konts                  as obj_act,
      SKAT.GLAccountName          as GL_DES, //cj=heck with function on this table as it has mutiple fields data
      marc.ConsumptionTaxCtrlCode as HSN,
      concat_with_space(
      concat_with_space(
      concat_with_space(
        T604N.ConsumptionTaxCtrlCodeText1,
        T604N.ConsumptionTaxCtrlCodeText2,
        1
      ),
      T604N.ConsumptionTaxCtrlCodeText3,
      1
      ),
      T604N.ConsumptionTaxCtrlCodeText4,
      1
      )                           as HSN_DES



}
********************************************************************

@AbapCatalog.viewEnhancementCategory: [#NONE]
@AccessControl.authorizationCheck: #NOT_REQUIRED
@EndUserText.label: 'Purchase Register 3'
@Metadata.ignorePropagatedAnnotations: true
@ObjectModel.usageType:{
    serviceQuality: #X,
    sizeCategory: #S,
    dataClass: #MIXED
}
define view entity ZI_PUR_REG3_T2
  as select distinct from ZI_PUR_REG2_t2                 as Acdoca
  //    inner join      I_Supplier                     as lfa1             on lfa1.Supplier = Acdoca.Supplier
    left outer join       I_SupplierInvoice              as rbkp             on rbkp.SupplierInvoice = Acdoca.Acdoca_ref_doc
//    left outer join       ZI_INCOMINGINVOICE             as rseg             on rseg.Ebeln = Acdoca.Pono
//    left outer  join        I_PurOrdItmPricingElementAPI01 as IMMPOITMPRCAPI01 on  IMMPOITMPRCAPI01.PurchaseOrder = Acdoca.Pono
//                                                                           and IMMPOITMPRCAPI01.PurchaseOrderItem =  Acdoca.Pono_item 
//                                                                             and IMMPOITMPRCAPI01.ConditionType = 'PB00'
//                                                                             or IMMPOITMPRCAPI01.ConditionType = 'P101'
  //    left outer join I_MaterialDocumentItem         as matdoc           on  matdoc.PurchaseOrder     = Acdoca.PurchasingDocument
  //                                                                       and matdoc.PurchaseOrderItem = Acdoca.PurchasingDocumentItem
    left outer join       I_InspectionLot                as qals             on  qals.MaterialDocument  = Acdoca.Grn_Document
                                                                             and qals.InspectionLotType = '01'
{



  key Acdoca.SourceLedger,
  key Acdoca.CompanyCode,
  key Acdoca.FiscalYear,
  key Acdoca.AccountingDocument,
  key Acdoca.LedgerGLLineItem,
      Acdoca.Supplier_no          as Supplier_no,
      Acdoca.Suppliername         as Suppliername,
      Acdoca.Plant                as Plant,
      Acdoca.Pono                 as Pono,
      Acdoca.Pono_item            as Pono_item,
      Acdoca.Podate               as Podate,
      Acdoca.Mon_no               as Mon_no,
      Acdoca.MONTH_NAME           as MONTH_NAME,
      Acdoca.region               as region,
      Acdoca.Description          as Description,
      Acdoca.Ven_leg_name         as Ven_leg_name,
      Acdoca.acdoca_Material      as acdoca_Material,
      Acdoca.AccountingDocument   as acdoca_AccountingDocument,
      Acdoca.Sup_inv              as Sup_inv,
      Acdoca.Sup_invdat           as Sup_invdat,
      Acdoca.sap_inv              as sap_inv,
      Acdoca.Post_dat             as Post_dat,
      Acdoca.acdoca_Material      as item_no,
      Acdoca.Inv_doc_type         as Inv_doc_type,
      Acdoca.acdoca_valu_area     as acdoca_valu_area,
      Acdoca.Acdoca_ref_doc       as Acdoca_ref_doc,



      //   key Acdoca.SourceLedger,
      //  key Acdoca.CompanyCode,
      //  key Acdoca.FiscalYear,
      //  key Acdoca.AccountingDocument,
      //  key Acdoca.LedgerGLLineItem,
      //  key Acdoca.Ledger,
      //       Acdoca.Supplier_no           as Supplier_no,
      //      lfa1.SupplierName             as Suppliername,
      Acdoca.gst                  as gst,
      Acdoca.gate_entry_no        as gate_entry_no,
      Acdoca.gate_entry_date      as gate_entry_date,
      //      lfa1.BusinessPartnerName2     as Ven_leg_name,
      //      Acdoca.ReferenceDocument      as Sup_inv,
      //      Acdoca.DocumentDate           as Sup_invdat,
      //      Acdoca.AccountingDocument     as sap_inv,
      //      Acdoca.PostingDate            as Post_dat,
      //      Acdoca.Material               as item_no,
      Acdoca.Item_des             as Item_des,
      Acdoca.Grn_Document         as Grn_Document, //confirm once
      Acdoca.Grn_Post_date        as Grn_Post_date,
      Acdoca.unit_om              as unit_om,
      @Semantics.quantity.unitOfMeasure: 'MaterialBaseUnit'
    Acdoca.inv_qty              as inv_qty,
      Acdoca.MaterialBaseUnit     as MaterialBaseUnit, // dummy
      @Semantics.quantity.unitOfMeasure: 'MaterialBaseUnit'
      Acdoca.Grn_Qty              as Grn_Qty,
      Acdoca.short_qty            as short_qty,

      Acdoca.obj_act                  as obj_act,
      Acdoca.GL_DES          as GL_DES, //cj=heck with function on this table as it has mutiple fields data
      Acdoca.HSN as HSN,
      Acdoca.HSN_DES as  HSN_DES, 

      rbkp.ExchangeRate                                                           as exchange_rate,
//     @Semantics.quantity.unitOfMeasure : 'inv_qty'
//      IMMPOITMPRCAPI01.ConditionRateValue                                        as Unit_rate,
//         Acdoca.inv_qty              as inv_qty,

//      @Semantics.amount.currencyCode: 'CurrencyField'
//      cast( Acdoca.inv_qty * IMMPOITMPRCAPI01.ConditionRateValue as abap.curr(16,2) ) as base_price,
//      Acdoca.currency                                                               as CurrencyField,
      @Semantics.quantity.unitOfMeasure: 'InspectionLotQuantityUnit'
      qals.InspLotQtyToFree                                                       as accp_qty,
      @Semantics.quantity.unitOfMeasure: 'InspectionLotQuantityUnit'
      qals.InspLotQtyToBlocked                                                    as rej_qty,
      qals.InspectionLotQuantityUnit                                              as InspectionLotQuantityUnit


}
***********************************************************************

@AbapCatalog.viewEnhancementCategory: [#NONE]
@AccessControl.authorizationCheck: #NOT_REQUIRED
@EndUserText.label: 'Purchase Register 4'
@Metadata.ignorePropagatedAnnotations: true
@ObjectModel.usageType:{
    serviceQuality: #X,
    sizeCategory: #S,
    dataClass: #MIXED
}
define view entity zi_pur_reg4_T2
  as select from    ZI_PUR_REG3_T2  as Acdoca
//    left outer join zi_pur_reg_igst as fright  on  fright.CompanyCode                  = Acdoca.CompanyCode
//                                               and fright.FiscalYear                   = Acdoca.FiscalYear
//                                               and fright.AccountingDocument           = Acdoca.AccountingDocument
//                                               and fright.LedgerGLLineItem             = Acdoca.LedgerGLLineItem
//                                               and fright.FinancialAccountType         = 'S'
//                                               and fright.TransactionTypeDetermination = 'FR1'
//    left outer join zi_pur_reg_igst as oth_bas on  oth_bas.CompanyCode                  =  Acdoca.CompanyCode
//                                               and oth_bas.FiscalYear                   =  Acdoca.FiscalYear
//                                               and oth_bas.AccountingDocument           =  Acdoca.AccountingDocument
//                                               and oth_bas.LedgerGLLineItem             =  Acdoca.LedgerGLLineItem
//                                               and oth_bas.FinancialAccountType         =  'S'
//                                               and oth_bas.TransactionTypeDetermination <> 'WRX'
//                                               and oth_bas.TransactionTypeDetermination <> 'JII'
//                                               and oth_bas.TransactionTypeDetermination <> 'JIC'
//                                               and oth_bas.TransactionTypeDetermination <> 'JIS'
//    left outer join zi_pur_reg_igst as tax_amt on  tax_amt.CompanyCode                  = Acdoca.CompanyCode
//                                               and tax_amt.FiscalYear                   = Acdoca.FiscalYear
//                                               and tax_amt.AccountingDocument           = Acdoca.AccountingDocument
//                                               and tax_amt.LedgerGLLineItem             = Acdoca.LedgerGLLineItem
//                                               and tax_amt.FinancialAccountType         = 'S'
//                                               and tax_amt.TransactionTypeDetermination = 'WRX'
//    left outer join zi_pur_reg_igst as IGST    on  IGST.CompanyCode                  = Acdoca.CompanyCode
//                                               and IGST.FiscalYear                   = Acdoca.FiscalYear
//                                               and IGST.AccountingDocument           = Acdoca.AccountingDocument
//                                               and IGST.LedgerGLLineItem             = Acdoca.LedgerGLLineItem
//                                               and IGST.FinancialAccountType         = 'S'
//                                               and IGST.TransactionTypeDetermination = 'JII'
//
//    left outer join zi_pur_reg_igst as CGST    on  CGST.CompanyCode                  = Acdoca.CompanyCode
//                                               and CGST.FiscalYear                   = Acdoca.FiscalYear
//                                               and CGST.AccountingDocument           = Acdoca.AccountingDocument
//                                               and CGST.LedgerGLLineItem             = Acdoca.LedgerGLLineItem
//                                               and CGST.FinancialAccountType         = 'S'
//                                               and CGST.TransactionTypeDetermination = 'JIC'
//
//    left outer join zi_pur_reg_igst as SGST    on  SGST.CompanyCode                  = Acdoca.CompanyCode
//                                               and SGST.FiscalYear                   = Acdoca.FiscalYear
//                                               and SGST.AccountingDocument           = Acdoca.AccountingDocument
//                                               and SGST.LedgerGLLineItem             = Acdoca.LedgerGLLineItem
//                                               and SGST.FinancialAccountType         = 'S'
//                                               and SGST.TransactionTypeDetermination = 'JIS'
//
//    left outer join zi_pur_reg_igst as FRE_PRO on  FRE_PRO.CompanyCode                  = Acdoca.CompanyCode
//                                               and FRE_PRO.FiscalYear                   = Acdoca.FiscalYear
//                                               and FRE_PRO.AccountingDocument           = Acdoca.AccountingDocument
//                                               and FRE_PRO.LedgerGLLineItem             = Acdoca.LedgerGLLineItem
//                                               and FRE_PRO.FinancialAccountType         = 'S'
//                                               and FRE_PRO.TransactionTypeDetermination = 'FR1'
//
//
//
//
//
//

{

  key Acdoca.SourceLedger,
  key Acdoca.CompanyCode,
  key Acdoca.FiscalYear,
  key Acdoca.AccountingDocument,
  key Acdoca.LedgerGLLineItem
//      Acdoca.Supplier_no                  as Supplier_no,
//      Acdoca.Suppliername                 as Suppliername,
//      Acdoca.Plant                        as Plant,
//      Acdoca.Pono                         as Pono,
//      Acdoca.Pono_item                    as Pono_item,
//      Acdoca.Podate                       as Podate,
//      Acdoca.Mon_no                       as Mon_no,
//      Acdoca.MONTH_NAME                   as MONTH_NAME,
//      Acdoca.region                       as region,
//      Acdoca.Description                  as Description,
//      Acdoca.Ven_leg_name                 as Ven_leg_name,
//      Acdoca.acdoca_Material              as acdoca_Material,
//      Acdoca.AccountingDocument           as acdoca_AccountingDocument,
//      Acdoca.Sup_inv                      as Sup_inv,
//      Acdoca.Sup_invdat                   as Sup_invdat,
//      Acdoca.sap_inv                      as sap_inv,
//      Acdoca.Post_dat                     as Post_dat,
//      Acdoca.acdoca_Material              as item_no,
//      Acdoca.Inv_doc_type                 as Inv_doc_type,
//      Acdoca.acdoca_valu_area             as acdoca_valu_area,
//      Acdoca.Acdoca_ref_doc               as Acdoca_ref_doc,
//
//      Acdoca.gst                          as gst,
//      Acdoca.gate_entry_no                as gate_entry_no,
//      Acdoca.gate_entry_date              as gate_entry_date,
//
//      Acdoca.Item_des                     as Item_des,
//      Acdoca.Grn_Document                 as Grn_Document, //confirm once
//      Acdoca.Grn_Post_date                as Grn_Post_date,
//      Acdoca.unit_om                      as unit_om,
//      @Semantics.quantity.unitOfMeasure: 'MaterialBaseUnit'
//      Acdoca.inv_qty                      as inv_qty,
//      Acdoca.MaterialBaseUnit             as MaterialBaseUnit, // dummy
//      @Semantics.quantity.unitOfMeasure: 'MaterialBaseUnit'
//      Acdoca.Grn_Qty                      as Grn_Qty,
//      Acdoca.short_qty                    as short_qty,
//
//      Acdoca.obj_act                      as obj_act,
//      Acdoca.GL_DES                       as GL_DES, //cj=heck with function on this table as it has mutiple fields data
//      Acdoca.HSN                          as HSN,
//      Acdoca.HSN_DES                      as HSN_DES,
//
//      Acdoca.exchange_rate                as exchange_rate,
////     @Semantics.quantity.unitOfMeasure : 'inv_qty'
////      Acdoca.Unit_rate                    as Unit_rate,
////               Acdoca.inv_qty              as inv_qty,
//
//      @Semantics.amount.currencyCode: 'CurrencyField'
////      Acdoca.base_price                   as base_price,
//      Acdoca.CurrencyField                as CurrencyField,
//      @Semantics.quantity.unitOfMeasure: 'InspectionLotQuantityUnit'
//      Acdoca.accp_qty                     as accp_qty,
//      @Semantics.quantity.unitOfMeasure: 'InspectionLotQuantityUnit'
//      Acdoca.rej_qty                      as rej_qty,
//      Acdoca.InspectionLotQuantityUnit    as InspectionLotQuantityUnit,
//      @Semantics.amount.currencyCode: 'CurrencyField'
//      fright.AmountInCompanyCodeCurrency  as Freight,
//      @Semantics.amount.currencyCode: 'CurrencyField'
//      oth_bas.AmountInCompanyCodeCurrency as other_basic,
//      @Semantics.amount.currencyCode: 'CurrencyField'
//      tax_amt.AmountInCompanyCodeCurrency as Tax_amt,
//      @Semantics.amount.currencyCode: 'CurrencyField'
//      IGST.AmountInCompanyCodeCurrency    as igst,
//      cast( cast ( IGST.AmountInCompanyCodeCurrency as abap.dec( 15,2 ) )
//              / cast ( tax_amt.AmountInCompanyCodeCurrency as abap.dec( 15,2 )  )
//              * 100 as abap.dec(16,2) )   as igst_per,
//      @Semantics.amount.currencyCode: 'CurrencyField'
//      CGST.AmountInCompanyCodeCurrency    as cgst,
//      cast( cast ( CGST.AmountInCompanyCodeCurrency as abap.dec( 15,2 ) )
//              / cast ( tax_amt.AmountInCompanyCodeCurrency as abap.dec( 15,2 )  )
//              * 100 as abap.dec(16,2) )   as cgst_per,
//      @Semantics.amount.currencyCode: 'CurrencyField'
//      SGST.AmountInCompanyCodeCurrency    as sgst,
//      cast( cast ( SGST.AmountInCompanyCodeCurrency as abap.dec( 15,2 ) )
//              / cast ( tax_amt.AmountInCompanyCodeCurrency as abap.dec( 15,2 )  )
//              * 100 as abap.dec(16,2) )   as sgst_per





}
************************************************************************************

@AbapCatalog.viewEnhancementCategory: [#NONE]
@AccessControl.authorizationCheck: #NOT_REQUIRED
@EndUserText.label: 'Purchase Register View 1'
@Metadata.ignorePropagatedAnnotations: true
@ObjectModel.usageType:{
    serviceQuality: #X,
    sizeCategory: #S,
    dataClass: #MIXED
}
define view entity ZI_PUR_REGS1
  as select from    ZI_REG_T2                  as rseg
    left outer join I_SupplierInvoice          as rbkp         on rbkp.SupplierInvoice = rseg.Belnr
    left outer join I_Supplier                 as lfa1         on lfa1.Supplier = rbkp.InvoicingParty
    left outer join I_SupplierCompany          as lfb1         on lfb1.Supplier = rbkp.InvoicingParty
    left outer join I_CountryText              as t005t        on  t005t.Country  = lfa1.Country
                                                               and t005t.Language = $session.system_language
    left outer join I_PurchasingDocument       as ekko         on ekko.PurchasingDocument = rseg.Ebeln
    left outer join I_PurchasingGroup          as t024         on t024.PurchasingGroup = ekko.PurchasingGroup
    left outer join I_CalendarMonthText        as T247         on  T247.CalendarMonth = substring(
      cast(
        ekko.CreationDate                      as abap.char(
                               8
                             )
      ), 5, 2
    )

                                                               and T247.Language      = $session.system_language
    left outer join I_RegionText               as t005s        on  t005s.Region   = lfa1.Region
                                                               and t005s.Country  = 'IN'
                                                               and t005s.Language = 'E'
    left outer join I_Businesspartnertaxnumber as DFKKBPTAXNUM on  DFKKBPTAXNUM.BusinessPartner = lfa1.Supplier
                                                               and DFKKBPTAXNUM.BPTaxType       = 'IN3'
    left outer join I_MaterialDescription      as makt         on makt.Material = rseg.Matnr
    left outer join I_ProductPlantBasic        as marc         on  marc.Product = rseg.Matnr
                                                               and marc.Plant   = rseg.Werks
    left outer join I_AE_CnsmpnTaxCtrlCodeTxt  as T604N        on  T604N.ConsumptionTaxCtrlCode = marc.ConsumptionTaxCtrlCode
                                                               and T604N.Language               = 'E'
                                                               and T604N.CountryCode            = 'IN'
    left outer join zportcodedet               as ZPORTCODEDET on ZPORTCODEDET.portcode = rbkp.DocumentHeaderText
    left outer join I_PurchaseOrderItemAPI01   as ekpo         on  ekpo.PurchaseOrder     = rseg.Ebeln
                                                               and ekpo.PurchaseOrderItem = rseg.Ebelp
{

  key rseg.Belnr                                   as Sap_inv,
  key rseg.Buzei                                   as lineitm,
  key rseg.Gjahr                                   as Gjahr,
      rseg.BUZEI6,
      rbkp.InvoicingParty                          as Supplier,
      rbkp.SupplierInvoiceIDByInvcgParty           as Supp_Inv,
      rbkp.SupplierInvoiceIDByInvcgParty           as Org_inv,
      rbkp.SupplierInvoiceIDByInvcgParty           as Billofentry,
      rbkp.DocumentDate                            as Supp_invdat,
      rbkp.DocumentDate                            as Billentrydat,
      rbkp.DocumentDate                            as Org_dat,
      rbkp.PostingDate                             as Postingdat,
      cast(rbkp.ExchangeRate as abap.dec( 9, 5 ) ) as Exchange_rate,
      //      rbkp.ExchangeRate                  as Exchange_rate,
      rbkp.DocumentCurrency                        as Currency,
      @Semantics.amount.currencyCode : 'Currency'
      rbkp.InvoiceGrossAmount                      as Gross_tot,
      rbkp.ReverseDocument                         as Cross_ref,
      rbkp.ReverseDocument                         as irreversed,
      rbkp.CompanyCode                             as compnay_code,
      lfa1.BusinessPartnerName1                    as Supname,
      lfa1.BusinessPartnerName2                    as Veborlegname,
      lfa1.Region                                  as Statecode,
      t005t.CountryName                            as Ven_cuntryname,
      //lfa1.
      rseg.Ebeln                                   as POno,
      rseg.Ebelp                                   as po_item,
      rseg.Werks                                   as plantcode,
      rseg.Matnr                                   as item_no,
      rseg.Meins                                   as Uom,
      @Semantics.quantity.unitOfMeasure: 'Uom'
      rseg.Menge                                   as inv_qty,
      makt.MaterialDescription                     as Mat_des,
      rseg.Lfbnr                                   as Grn_doc,
      rseg.Lfpos                                   as Grn_itm,
      ekko.CreationDate                            as Podate,
      ekko.PurchasingGroup                         as Purchase_grp,
      t024.PurchasingGroupName                     as Purchase_grpdes,
      T247.CalendarMonth                           as Mon_no,
      T247.CalendarMonthName                       as MONTH_NAME,
      t005s.RegionName                             as Description,
      DFKKBPTAXNUM.BPTaxNumber                     as gst,
      case
       when DFKKBPTAXNUM.BPTaxNumber = ' '
       then 'No'
       else 'Yes'
      end                                          as gst_elg,
      marc.ConsumptionTaxCtrlCode                  as HSN,
      T604N.ConsumptionTaxCtrlCodeText1            as Hsn_des,
      zportcodedet.portdescription                 as port_des,
      @Semantics.amount.currencyCode : 'Currency'
      ekpo.NetPriceAmount                          as Unit_rate,
      lfb1.MinorityGroup                           as industry_class,
      case
       when lfa1.IN_GSTSupplierClassification = '0'
       then 'No'
       else 'Yes'
      end                                          as ven_class,
      lfa1.CityName

}
****************************************************************************

@AbapCatalog.viewEnhancementCategory: [#NONE]
@AccessControl.authorizationCheck: #NOT_REQUIRED
@EndUserText.label: 'Purchase Register View 2'
@Metadata.ignorePropagatedAnnotations: true
@ObjectModel.usageType:{
    serviceQuality: #X,
    sizeCategory: #S,
    dataClass: #MIXED
}
define view entity ZI_PUR_REGS2

  as select distinct from ZI_PURCHASEREG1 as rbkp
    left outer join       zgtpassitem     as gtpitem   on rbkp.xblnr = gtpitem.invoiceno
    left outer join       zgatepassheader as gtpheader on gtpitem.headeruuid = gtpheader.headeruuid
{
  key rbkp.belnr,
      //  key gtpheader.headeruuid     as headerid,
      //  key gtpitem.itemuuid         as Itemuuid,
      gtpitem.invoiceno        as gatepass_xblnr,
      gtpheader.vechilecnumber as Contain_id,
      gtpheader.gatepassno     as gate_entry_no,
      gtpheader.createdat      as Gateentrydat,
      gtpheader.lrnumber       as Lr_no,
      gtpheader.lrdate         as Lr_date,
      gtpitem.ewaybillno       as ewaybill,
      gtpitem.ewaybilldate     as ewaybilldate,
      gtpitem.irnnumber        as Eirn_no,
      gtpitem.invoiceno


}
//  as select distinct from zi_gatepasstab_view as zgtpassitem
//    left outer join       zi_gatepasstab_head as zgatehead on zgatehead.Headeruuid = zgtpassitem.Headeruuid
//
//
//
//{
//  key zgtpassitem.Itemuuid     as Itemuuid,
//      zgatehead.Headeruuid     as headerid,
//      zgtpassitem.Invoiceno    as gatepass_xblnr,
//      zgatehead.Vechilecnumber as Contain_id,
//      zgatehead.Gatepassno     as gate_entry_no,
//      zgatehead.Createdat      as Gateentrydat,
//      zgatehead.Lrnumber       as Lr_no,
//      zgatehead.Lrdate         as Lr_date,
//      zgtpassitem.Ewaybillno   as ewaybill,
//      zgtpassitem.Ewaybilldate as ewaybilldate,
//      zgtpassitem.Irnnumber    as Eirn_no
//
//
//}
***************************************************************************

@AbapCatalog.viewEnhancementCategory: [#NONE]
@AccessControl.authorizationCheck: #NOT_REQUIRED
@EndUserText.label: 'Purchase Register View 3'
@Metadata.ignorePropagatedAnnotations: true
@ObjectModel.usageType:{
    serviceQuality: #X,
    sizeCategory: #S,
    dataClass: #MIXED
}
define view entity ZI_PUR_REGS3 as select 
from ICA_MatchingJournalEntryItem as Acdoca
left outer join I_AccountingDocumentTypeText as t003 on t003.AccountingDocumentType = Acdoca.AccountingDocumentType
                                                    and t003.Language = 'E'
//   left outer join     I_ProductValuation        as mbew  on  mbew.Product       = Acdoca.Product 
//                                                             and mbew.ValuationArea = Acdoca.ValuationArea
//left outer  join       ZI_T030_t2                as t030  on t030.bklas = mbew.ValuationClass
//                                                       and t030.ktopl = 'RSBO'
//                                                       and t030.ktosl = 'WRX'
//  left outer  join         I_GLAccountText           as SKA1  on  SKA1.GLAccount = t030.konts
//                                                             and SKA1.Language  = $session.system_language
//   left outer  join        I_PurOrdItmPricingElementAPI01 as IMMPOITMPRCAPI01 on  IMMPOITMPRCAPI01.PurchaseOrder = Acdoca.PURCHASEORDER
//                                                                           and IMMPOITMPRCAPI01.PurchaseOrderItem =  Acdoca.PurchasingDocumentItem
{

 key Acdoca.SourceLedger as SourceLedger1 ,
  key Acdoca.CompanyCode as CompanyCode1,
  key Acdoca.AccountingDocument as AccountingDocument1,
  key Acdoca.LedgerGLLineItem as LedgerGLLineItem1,
  key Acdoca.FiscalYear as FiscalYear1,

Acdoca.PurchasingDocument,
Acdoca.PurchasingDocumentItem,
Acdoca.ReferenceDocument as awref,
t003.AccountingDocumentTypeName as Inv_doc_typ
//  t030.konts                  as obj_act,
//  SKA1.GLAccountName          as Acc_des
//  IMMPOITMPRCAPI01.

    
}

where
//      acdoca.CompanyCode               =  '1000'
//  and acdoca.FiscalYear                =  '2025'
   Acdoca.ReferenceDocumentItem     <> '000000'
  and Acdoca.GLBusinessTransactionType =  'RMRP'
  and Acdoca.SourceLedger              =  '0L'

**************************************************************************

@AbapCatalog.viewEnhancementCategory: [#NONE]
@AccessControl.authorizationCheck: #NOT_REQUIRED
@EndUserText.label: 'Purchase Tegister View 4'
@Metadata.ignorePropagatedAnnotations: true
@ObjectModel.usageType:{
    serviceQuality: #X,
    sizeCategory: #S,
    dataClass: #MIXED
}
define view entity ZI_PUR_REGS4 
as select from ZI_MATDOC_T2         as matdoc

{
key Key1,
key Key2,
key Key3,
key Key4,
key Key5,
key Key6,
Lfbnr,
Lfpos,
Budat as Grn_podate,
Meins,
Mblnr,
 @Semantics.quantity.unitOfMeasure : 'Meins'
Menge
    
}
****************************************************************

@AbapCatalog.viewEnhancementCategory: [#NONE]
@AccessControl.authorizationCheck: #NOT_REQUIRED
@EndUserText.label: 'Purchase Register View 5'
@Metadata.ignorePropagatedAnnotations: true
@ObjectModel.usageType:{
    serviceQuality: #X,
    sizeCategory: #S,
    dataClass: #MIXED
}
define view entity ZI_PUR_REGS5
  as select distinct from ICA_MatchingJournalEntryItem   as acdoca
    left outer join       zi_pur_reg_igst                as fright    on  fright.ReferenceDocument            = acdoca.ReferenceDocument
                                                                      and fright.ReferenceDocumentItem        = acdoca.ReferenceDocumentItem
                                                                      and fright.CompanyCode                  = acdoca.CompanyCode
                                                                      and fright.FiscalYear                   = acdoca.FiscalYear
    //                                               and fright.AccountingDocument           = Acdoca.AccountingDocument
    //                                               and fright.LedgerGLLineItem             = Acdoca.LedgerGLLineItem
                                                                      and fright.FinancialAccountType         = 'S'
                                                                      and fright.TransactionTypeDetermination = 'FR1'
    left outer join       zi_pur_reg_igst                as oth_bas

                                                                      on  oth_bas.ReferenceDocument            =  acdoca.ReferenceDocument
                                                                      and oth_bas.ReferenceDocumentItem        =  acdoca.ReferenceDocumentItem
                                                                      and oth_bas.CompanyCode                  =  acdoca.CompanyCode
                                                                      and oth_bas.FiscalYear                   =  acdoca.FiscalYear
    //                                               and oth_bas.AccountingDocument           =  Acdoca.AccountingDocument
    //                                               and oth_bas.LedgerGLLineItem             =  Acdoca.LedgerGLLineItem
                                                                      and oth_bas.FinancialAccountType         =  'S'
                                                                      and oth_bas.TransactionTypeDetermination <> 'WRX'
                                                                      and oth_bas.TransactionTypeDetermination <> 'JII'
                                                                      and oth_bas.TransactionTypeDetermination <> 'JIC'
                                                                      and oth_bas.TransactionTypeDetermination <> 'JIS'
    left outer join       zi_pur_reg_igst                as tax_amt   on  tax_amt.ReferenceDocument     = acdoca.ReferenceDocument
                                                                      and tax_amt.ReferenceDocumentItem = acdoca.ReferenceDocumentItem

                                                                      and tax_amt.CompanyCode           = acdoca.CompanyCode
                                                                      and tax_amt.FiscalYear            = acdoca.FiscalYear
  //                                                           and tax_amt.AccountingDocument           = Acdoca.AccountingDocument
  //                                                           and tax_amt.LedgerGLLineItem             = Acdoca.LedgerGLLineItem
  //////                                                                      and tax_amt.FinancialAccountType         = 'S'
  //////                                                                      and tax_amt.TransactionTypeDetermination = 'WRX'
  ////    left outer join       zi_pur_reg_igst                as IGST      on  IGST.ReferenceDocument            = acdoca.ReferenceDocument
  ////                                                                      and IGST.ReferenceDocumentItem        = acdoca.ReferenceDocumentItem
  ////
  ////                                                                      and IGST.CompanyCode                  = acdoca.CompanyCode
  ////                                                                      and IGST.FiscalYear                   = acdoca.FiscalYear
  ////    //                                                           and IGST.AccountingDocument           = Acdoca.AccountingDocument
  ////    //                                                           and IGST.LedgerGLLineItem             = Acdoca.LedgerGLLineItem
  ////                                                                      and IGST.FinancialAccountType         = 'S'
  ////                                                                      and IGST.TransactionTypeDetermination = 'JII'
  ////  //
  ////    left outer join       zi_pur_reg_igst                as CGST      on  CGST.ReferenceDocument            = acdoca.ReferenceDocument
  ////                                                                      and CGST.ReferenceDocumentItem        = acdoca.ReferenceDocumentItem
  ////
  ////                                                                      and CGST.CompanyCode                  = acdoca.CompanyCode
  ////                                                                      and CGST.FiscalYear                   = acdoca.FiscalYear
  ////    //                                                           and CGST.AccountingDocument           = Acdoca.AccountingDocument
  ////    //                                                           and CGST.LedgerGLLineItem             = Acdoca.LedgerGLLineItem
  ////                                                                      and CGST.FinancialAccountType         = 'S'
  ////                                                                      and CGST.TransactionTypeDetermination = 'JIC'
  ////  //
  ////    left outer join       zi_pur_reg_igst                as SGST      on  SGST.ReferenceDocument            = acdoca.ReferenceDocument
  ////                                                                      and SGST.ReferenceDocumentItem        = acdoca.ReferenceDocumentItem
  ////
  ////                                                                      and SGST.CompanyCode                  = acdoca.CompanyCode
  ////                                                                      and SGST.FiscalYear                   = acdoca.FiscalYear
  ////    //                                                           and SGST.AccountingDocument           = Acdoca.AccountingDocument
  ////    //                                                           and SGST.LedgerGLLineItem             = Acdoca.LedgerGLLineItem
  ////                                                                      and SGST.FinancialAccountType         = 'S'
  ////                                                                      and SGST.TransactionTypeDetermination = 'JIS'
  ////
    left outer join       zi_pur_reg_igst                as FRE_PRO   on  FRE_PRO.ReferenceDocument            = acdoca.ReferenceDocument
                                                                      and FRE_PRO.ReferenceDocumentItem        = acdoca.ReferenceDocumentItem

                                                                      and FRE_PRO.CompanyCode                  = acdoca.CompanyCode
                                                                      and FRE_PRO.FiscalYear                   = acdoca.FiscalYear
    //                                                           and FRE_PRO.AccountingDocument           = Acdoca.AccountingDocument
    //                                                           and FRE_PRO.LedgerGLLineItem             = Acdoca.LedgerGLLineItem
                                                                      and FRE_PRO.FinancialAccountType         = 'S'
                                                                      and FRE_PRO.TransactionTypeDetermination = 'FR1'

    left outer join       I_Withholdingtaxitem           as WITH_ITEM on  WITH_ITEM.AccountingDocument     = acdoca.AccountingDocument
                                                                      and WITH_ITEM.AccountingDocumentItem = acdoca.AccountingDocumentItem

  //    left outer join       I_SupplierWithHoldingTax       as lfbw             on lfbw.Supplier = acdoca.Supplier
  //                                                                            and lfbw.CompanyCode = acdoca.CompanyCode
    left outer join       I_ExtendedWhldgTaxCodeText     as T059ZT    on  T059ZT.WithholdingTaxCode = WITH_ITEM.WithholdingTaxCode
                                                                      and T059ZT.Language           = 'E'
                                                                      and T059ZT.WithholdingTaxType = WITH_ITEM.WithholdingTaxType
  //
    left outer join       I_PurchasingDocument           as ekko      on ekko.PurchasingDocument = acdoca.PurchasingDocument
  //
    left outer join       I_Product                      as mara      on mara.Product = acdoca.Product
  //
  //    left outer join       I_PurOrdItmPricingElementAPI01 as IMMPOITMPRCAPI01 on  IMMPOITMPRCAPI01.PurchaseOrder     = acdoca.PurchasingDocument
  //                                                                             and IMMPOITMPRCAPI01.PurchaseOrderItem = acdoca.PurchasingDocumentItem
  //
    left outer join       I_ProductValuation             as mbew      on  mbew.Product       = acdoca.Product
                                                                      and mbew.ValuationArea = acdoca.ValuationArea
  //    left outer join       ZI_T030_t2                   as t030    on  t030.bklas = mbew.ValuationClass
  //                                                                  and t030.ktopl = 'RSBO'
  //                                                                  and t030.ktosl = 'WRX'

  //    left outer join       I_GLAccountText              as SKA1    on  SKA1.GLAccount = t030.konts
  //                                                                  and SKA1.Language  = $session.system_language
    left outer join       ZI_MATDOC_T2                   as matdoc    on  matdoc.Eblen = acdoca.PurchasingDocument
                                                                      and matdoc.Ebelp = acdoca.PurchasingDocumentItem

    left outer join       I_InspectionLot                as qals      on  qals.MaterialDocument  = matdoc.Mblnr
                                                                      and qals.InspectionLotType = '01'

    left outer join       I_AccountingDocumentTypeText   as t003      on  t003.AccountingDocumentType = acdoca.AccountingDocumentType
                                                                      and t003.Language               = 'E'

    left outer join       I_GLAccountText                as SKAT      on  SKAT.GLAccount       = acdoca.GLAccount
                                                                      and SKAT.ChartOfAccounts = 'RSBO'
                                                                      and SKAT.Language        = 'E'

    left outer join       I_ProductPurchaseTax           as mlan      on  mlan.Product               = acdoca.Product
                                                                      and mlan.SourceLocationCountry = 'IN'
    left outer join       I_PurProductTaxClassificationT as TMKM1T    on  TMKM1T.Language                      = 'E'
                                                                      and TMKM1T.DestinationCountry            = 'IN'
                                                                      and TMKM1T.ProdPurchaseTaxClassification = mlan.TaxIndicator
{

  key    acdoca.SourceLedger,
  key    acdoca.CompanyCode,
  key    acdoca.AccountingDocument,
  key    acdoca.LedgerGLLineItem,
  key    acdoca.FiscalYear,
         ////      @Semantics.amount.currencyCode: 'CurrencyField'
         ////      IGST.AmountInCompanyCodeCurrency    as IGSTPER,
         ////      @Semantics.amount.currencyCode: 'CurrencyField'
         ////      CGST.AmountInCompanyCodeCurrency    as CGSTPER,
         ////      @Semantics.amount.currencyCode: 'CurrencyField'
         ////      SGST.AmountInCompanyCodeCurrency    as SGSTPER,

  key    acdoca.ReferenceDocument,
  key    acdoca.ReferenceDocumentItem,
         acdoca.Supplier                     as Supplier1,
         acdoca.MasterFixedAsset             as asset_Number,
         acdoca.CompanyCodeCurrency          as CurrencyField,
         @Semantics.amount.currencyCode: 'CurrencyField'
         fright.AmountInCompanyCodeCurrency  as fright,
         @Semantics.amount.currencyCode: 'CurrencyField'
         oth_bas.AmountInCompanyCodeCurrency as oth_bas,
         @Semantics.amount.currencyCode: 'CurrencyField'
         tax_amt.AmountInCompanyCodeCurrency as tax_amt,
         //      @Semantics.amount.currencyCode: 'CurrencyField'
         //      IGST.AmountInCompanyCodeCurrency                                      as igst,
         //      //  @Semantics.amount.currencyCode: 'CurrencyField'
         //      //  CGST.AmountInCompanyCodeCurrency    as cgst,
         //      //  @Semantics.amount.currencyCode: 'CurrencyField'
         //      //  SGST.AmountInCompanyCodeCurrency    as sgst,
         ////      cast( cast ( IGST.AmountInCompanyCodeCurrency as abap.dec( 15,2 ) )
         ////                  / cast ( tax_amt.AmountInCompanyCodeCurrency as abap.dec( 15,2 )  )
         ////                  * 100 as abap.dec(16,2) ) as igst_per,
         ////      //      @Semantics.amount.currencyCode: 'CurrencyField'
         ////      //      CGST.AmountInCompanyCodeCurrency                                      as cgst,
         ////      cast( cast ( CGST.AmountInCompanyCodeCurrency as abap.dec( 15,2 ) )
         ////              / cast ( tax_amt.AmountInCompanyCodeCurrency as abap.dec( 15,2 )  )
         ////              * 100 as abap.dec(16,2) )     as cgst_per,
         ////      //      @Semantics.amount.currencyCode: 'CurrencyField'
         ////      //      SGST.AmountInCompanyCodeCurrency                                      as sgst,
         ////      cast( cast ( SGST.AmountInCompanyCodeCurrency as abap.dec( 15,2 ) )
         ////              / cast ( tax_amt.AmountInCompanyCodeCurrency as abap.dec( 15,2 )  )
         ////              * 100 as abap.dec(16,2) )     as sgst_per,
         @Semantics.amount.currencyCode: 'CurrencyField'
         FRE_PRO.AmountInCompanyCodeCurrency as FRE_PRO,
         T059ZT.WhldgTaxCodeName             as TDS_sec,
         concat(
         concat( ekko.IncotermsClassification, '-' ),
         ekko.IncotermsTransferLocation
         )                                   as inco_term,
         ekko.PaymentTerms                   as Payment_terms,
         case
               when mara.ProductType = 'ZSER' or mara.ProductType = 'ZDIN'
               then 'Service'
               else 'Goods'
           end                               as MaterialTypeCategory,
         qals.InspectionLotQuantityUnit,
         @Semantics.quantity.unitOfMeasure: 'InspectionLotQuantityUnit'
         qals.InspLotQtyToFree               as Accpte_qty,
         @Semantics.quantity.unitOfMeasure: 'InspectionLotQuantityUnit'
         qals.InspLotQtyToBlocked            as Rej_qty,
         t003.AccountingDocumentTypeName     as Inv_doc_typ,
         acdoca.GLAccount                    as obj_gl,
         SKAT.GLAccountName                  as ACC_DES,
         acdoca.MasterFixedAsset             as Asst_no,
         TMKM1T.ProdPurTaxClassificationName as NonGST_item,
         //
         matdoc.Budat                        as postingDate,
         @Semantics.quantity.unitOfMeasure : 'Meins'
         matdoc.Menge                        as grnqty,
         matdoc.Meins,
         @Semantics.quantity.unitOfMeasure : 'Meins'
         qals.InspLotQtyToFree               as acceptedqty,
         @Semantics.quantity.unitOfMeasure : 'Meins'
         qals.InspLotQtyToBlocked            as rejectedqty
         //
         //      t030.konts                                                            as obj_act
         //      SKA1.GLAccountName                                                    as Acc_des
         //      IMMPOITMPRCAPI01.ConditionRateValue                                   as Unit_rate1





}

where
  //      acdoca.CompanyCode               =  '1000'
  //  and acdoca.FiscalYear                =  '2025'
      acdoca.ReferenceDocumentItem     <> '000000'
  and acdoca.GLBusinessTransactionType =  'RMRP'
  and acdoca.SourceLedger              =  '0L'

*************************************************************************

@AccessControl.authorizationCheck: #NOT_REQUIRED
@EndUserText.label: 'Purchase Register View Root'
//@Metadata.ignorePropagatedAnnotations: true
@Metadata.allowExtensions: true
define root view entity ZI_PUR_REGS5_root
  as select distinct from ZI_PUR_REGS1 as ZI_PUR_REGS1

    left outer join       ZI_PUR_REGS2 as ZI_PUR_REGS2 on ZI_PUR_REGS2.gatepass_xblnr = ZI_PUR_REGS1.Supp_Inv

  //    left outer join ZI_PUR_REGS3 as ZI_PUR_REGS3 on  ZI_PUR_REGS3.PurchasingDocument     = ZI_PUR_REGS1.POno
  //                                                 and ZI_PUR_REGS3.PurchasingDocumentItem = ZI_PUR_REGS1.po_item
  //
    left outer join       ZI_PUR_REGS5 as ZI_PUR_REGS5 on  ZI_PUR_REGS5.ReferenceDocument     = ZI_PUR_REGS1.Sap_inv
                                                       and ZI_PUR_REGS5.ReferenceDocumentItem = ZI_PUR_REGS1.lineitm
                                                       and ZI_PUR_REGS5.FiscalYear            = ZI_PUR_REGS1.Gjahr
                                                       and ZI_PUR_REGS5.CompanyCode           = ZI_PUR_REGS1.compnay_code
    left outer join       ZI_PURCHASEREG3              on  ZI_PUR_REGS1.Sap_inv = ZI_PURCHASEREG3.belnr
                                                       and ZI_PUR_REGS1.lineitm = ZI_PURCHASEREG3.buzei
    left outer join       ZI_PUR_REGS6 as ZI_PUR_REGS6 on  ZI_PUR_REGS6.Belnr = ZI_PUR_REGS1.Sap_inv
                                                       and ZI_PUR_REGS6.Gjahr = ZI_PUR_REGS1.Gjahr
                                                       and ZI_PUR_REGS6.Bukrs = ZI_PUR_REGS1.compnay_code
    left outer join       ZI_PURCHASEREG2              on  ZI_PUR_REGS1.Sap_inv = ZI_PURCHASEREG2.belnr
                                                       and ZI_PUR_REGS1.Gjahr   = ZI_PURCHASEREG2.gjahr
                                                       and ZI_PUR_REGS1.BUZEI6  = ZI_PURCHASEREG2.Buzei

  //      inner join ZI_PUR_REGS4  as ZI_PUR_REGS4  on ZI_PUR_REGS4.Lfbnr = ZI_PUR_REGS1.Grn_doc
  //                                                   and ZI_PUR_REGS4.Lfpos = ZI_PUR_REGS1.Grn_itm



  //  //composition of target_data_source_name as _association_name
{

  key ZI_PUR_REGS1.Sap_inv,
  key ZI_PUR_REGS1.lineitm,
  key ZI_PUR_REGS1.Gjahr,
      ////      ZI_PUR_REGS2.Itemuuid,
      ZI_PUR_REGS5.SourceLedger,
      ZI_PUR_REGS5.CompanyCode,
      ZI_PUR_REGS5.AccountingDocument,
      ZI_PUR_REGS5.LedgerGLLineItem,
      ZI_PUR_REGS5.FiscalYear,
      @Semantics.quantity.unitOfMeasure : 'Meins'
      ZI_PUR_REGS5.grnqty,
      ZI_PUR_REGS5.Meins,
      //      ZI_PUR_REGS6.Bukrs,
      //      ZI_PUR_REGS6.Belnr,
      //      ZI_PUR_REGS6.Buzei,
      //      ZI_PUR_REGS6.Bukrs1,
      ZI_PUR_REGS1.Supplier,
      ZI_PUR_REGS1.Supp_Inv,
      ZI_PUR_REGS1.Billofentry,
      ZI_PUR_REGS1.Supp_invdat,
      ZI_PUR_REGS1.Billentrydat,
      ZI_PUR_REGS1.Postingdat,
      ZI_PUR_REGS1.Exchange_rate,
      ZI_PUR_REGS1.Currency,
      ZI_PUR_REGS1.Gross_tot,
      ZI_PUR_REGS1.Cross_ref,
      ZI_PUR_REGS1.irreversed,
      ZI_PUR_REGS1.compnay_code,
      ZI_PUR_REGS1.Supname,
      ZI_PUR_REGS1.Veborlegname,
      ZI_PUR_REGS1.Statecode,
      ZI_PUR_REGS1.industry_class,
      ZI_PUR_REGS1.Ven_cuntryname,
      ZI_PUR_REGS1.POno,
      ZI_PUR_REGS1.po_item,
      ZI_PUR_REGS1.plantcode,
      ZI_PUR_REGS1.item_no,
      ZI_PUR_REGS1.Uom,
      ZI_PUR_REGS1.inv_qty,
      ZI_PUR_REGS1.Mat_des,
      ZI_PUR_REGS1.Grn_doc,
      ZI_PUR_REGS1.Grn_itm,
      ZI_PUR_REGS1.Podate,
      ZI_PUR_REGS1.Purchase_grp,
      ZI_PUR_REGS1.Purchase_grpdes,
      ZI_PUR_REGS1.Mon_no,
      ZI_PUR_REGS1.MONTH_NAME,
      ZI_PUR_REGS1.Description,
      ZI_PUR_REGS1.gst,
      ZI_PUR_REGS1.gst_elg,
      ZI_PUR_REGS1.HSN,
      ZI_PUR_REGS1.Hsn_des,
      ZI_PURCHASEREG2.foriegnbaseprice,
      ZI_PUR_REGS1.port_des,
      ZI_PUR_REGS1.Unit_rate,
      ZI_PUR_REGS1.Org_inv,
      ZI_PUR_REGS1.Org_dat,
      ////      ZI_PUR_REGS2.headerid,
      ZI_PUR_REGS2.gatepass_xblnr,
      ZI_PUR_REGS2.Contain_id,
      ZI_PUR_REGS2.gate_entry_no,
      ZI_PUR_REGS2.Gateentrydat,
      ZI_PUR_REGS2.Lr_no,
      ZI_PUR_REGS2.Lr_date,
      ZI_PUR_REGS2.ewaybill,
      ZI_PUR_REGS2.ewaybilldate,
      ZI_PUR_REGS2.Eirn_no,
      ZI_PUR_REGS5.ReferenceDocument,
      ZI_PUR_REGS5.ReferenceDocumentItem,
      ZI_PUR_REGS5.Supplier1,
      ZI_PUR_REGS5.asset_Number,
      ZI_PUR_REGS5.CurrencyField,
      ZI_PUR_REGS5.fright,
      ZI_PUR_REGS5.oth_bas,
      ZI_PUR_REGS5.tax_amt,
      ZI_PUR_REGS5.FRE_PRO,
      ZI_PUR_REGS5.TDS_sec,
      ZI_PUR_REGS5.inco_term,
      ZI_PUR_REGS5.Payment_terms,
      ZI_PUR_REGS5.MaterialTypeCategory,
      ZI_PURCHASEREG3.cgst_amt                                                  as CGST,
      ZI_PURCHASEREG3.sgst_amt                                                  as SGST,
      ZI_PURCHASEREG3.Igst_amt                                                  as IGST,
      ZI_PURCHASEREG3.waers,
      //      ZI_PUR_REGS6.Waers,
      //      ZI_PUR_REGS6.Ktosl,
      //      ZI_PUR_REGS6.CGST,
      ZI_PUR_REGS6.CGST_PER,
      //      ZI_PUR_REGS6.SGST,
      ZI_PUR_REGS6.SGST_PER,
      //      ZI_PUR_REGS6.IGST,
      ZI_PUR_REGS6.IGST_PER,
      ZI_PUR_REGS5.ACC_DES,
      ZI_PUR_REGS5.obj_gl,
      ZI_PUR_REGS5.Inv_doc_typ,
      ZI_PUR_REGS5.Asst_no,
      ZI_PUR_REGS5.NonGST_item,
      ZI_PUR_REGS5.postingDate,
      @Semantics.quantity.unitOfMeasure : 'Meins'
      cast( ZI_PUR_REGS1.inv_qty - ZI_PUR_REGS5.grnqty as abap.quan( 13, 3 )  ) as zerror,
      ZI_PUR_REGS5.acceptedqty,
      ZI_PUR_REGS5.rejectedqty,
      ZI_PUR_REGS1.ven_class,
      ZI_PUR_REGS1.CityName,
      ZI_PUR_REGS6.isreversecharge

      ////      @Semantics.amount.currencyCode: 'CurrencyField'
      ////      cast( ZI_PUR_REGS1.inv_qty *  ZI_PUR_REGS5.Unit_rate1  as abap.curr(16,2) ) as base_price
      //ZI_PUR_REGS6.Waers,
      //ZI_PUR_REGS6.Ktosl,
      //ZI_PUR_REGS6.CGST,
      //ZI_PUR_REGS6.CGST_PER,
      //ZI_PUR_REGS6.SGST,
      //ZI_PUR_REGS6.SGST_PER,
      //ZI_PUR_REGS6.IGST,
      //ZI_PUR_REGS6.IGST_PER
      //ZI_PUR_REGS5.Unit_rate1
      //ZI_PUR_REGS3.PurchasingDocument,
      //ZI_PUR_REGS3.PurchasingDocumentItem,
      //ZI_PUR_REGS3.awref,
      //      ZI_PUR_REGS5.Inv_doc_typ
      //ZI_PUR_REGS3.obj_act,
      //ZI_PUR_REGS3.Acc_des
      //  key ZI_PUR_REGS1.Sap_inv,
      //  key ZI_PUR_REGS1.lineitm,
      //  key ZI_PUR_REGS1.Gjahr
      ////  key ZI_PUR_REGS2.Itemuuid,
      ////  key ZI_PUR_REGS3.SourceLedger1,
      ////  key ZI_PUR_REGS3.CompanyCode1,
      ////  key ZI_PUR_REGS3.AccountingDocument1,
      ////  key ZI_PUR_REGS3.LedgerGLLineItem1,
      ////  key ZI_PUR_REGS3.FiscalYear1,
      ////  key ZI_PUR_REGS5.SourceLedger,
      ////  key ZI_PUR_REGS5.CompanyCode,
      ////  key ZI_PUR_REGS5.AccountingDocument,
      ////  key ZI_PUR_REGS5.LedgerGLLineItem,
      ////  key ZI_PUR_REGS5.FiscalYear,
      //      ZI_PUR_REGS1.Supplier,
      //      ZI_PUR_REGS1.Supp_Inv,
      //      ZI_PUR_REGS1.Billofentry,
      //      ZI_PUR_REGS1.Supp_invdat,
      //      ZI_PUR_REGS1.Billentrydat,
      //      ZI_PUR_REGS1.Postingdat,
      //      ZI_PUR_REGS1.Exchange_rate,
      //      ZI_PUR_REGS1.Currency,
      //      ZI_PUR_REGS1.Gross_tot,
      //      ZI_PUR_REGS1.Cross_ref,
      //      ZI_PUR_REGS1.Supname,
      //      ZI_PUR_REGS1.Veborlegname,
      //      ZI_PUR_REGS1.Statecode,
      //      ZI_PUR_REGS1.Ven_cuntryname,
      //      ZI_PUR_REGS1.POno,
      //      ZI_PUR_REGS1.po_item,
      //      ZI_PUR_REGS1.plantcode,
      //      ZI_PUR_REGS1.item_no,
      //      ZI_PUR_REGS1.Uom,
      //      ZI_PUR_REGS1.inv_qty,
      //      ZI_PUR_REGS1.Mat_des,
      //      ZI_PUR_REGS1.Grn_doc,
      //      ZI_PUR_REGS1.Grn_itm,
      //      ZI_PUR_REGS1.Podate,
      //      ZI_PUR_REGS1.Purchase_grp,
      //      ZI_PUR_REGS1.Purchase_grpdes,
      //      ZI_PUR_REGS1.Mon_no,
      //      ZI_PUR_REGS1.MONTH_NAME,
      ////      ZI_PUR_REGS1.Description,
      //      ZI_PUR_REGS1.gst,
      //      ZI_PUR_REGS1.gst_elg,
      //      ZI_PUR_REGS1.HSN,
      //      ZI_PUR_REGS1.Hsn_des,
      //      ZI_PUR_REGS1.port_des,
      //      ZI_PUR_REGS1.Unit_rate
      ////      ZI_PUR_REGS2.headerid,
      ////      ZI_PUR_REGS2.gatepass_xblnr,
      ////      ZI_PUR_REGS2.Contain_id,
      ////      ZI_PUR_REGS2.gate_entry_no,
      ////      ZI_PUR_REGS2.Gateentrydat,
      ////      ZI_PUR_REGS2.Lr_no,
      ////      ZI_PUR_REGS2.Lr_date,
      ////      ZI_PUR_REGS2.ewaybill,
      ////      ZI_PUR_REGS2.ewaybilldate,
      ////      ZI_PUR_REGS2.Eirn_no
      ////      ZI_PUR_REGS3.PurchasingDocument,
      ////      ZI_PUR_REGS3.PurchasingDocumentItem,
      ////      ZI_PUR_REGS3.awref,
      ////      ZI_PUR_REGS3.Inv_doc_typ,
      ////      ZI_PUR_REGS3.obj_act,
      ////      ZI_PUR_REGS3.Acc_des,
      ////      ZI_PUR_REGS5.ReferenceDocument,
      ////      ZI_PUR_REGS5.ReferenceDocumentItem,
      ////      ZI_PUR_REGS5.Supplier1,
      ////      ZI_PUR_REGS5.asset_Number,
      ////      ZI_PUR_REGS5.CurrencyField,
      ////      ZI_PUR_REGS5.fright,
      ////      ZI_PUR_REGS5.oth_bas,
      ////      ZI_PUR_REGS5.tax_amt,
      ////      ZI_PUR_REGS5.igst,
      ////      ZI_PUR_REGS5.igst_per,
      ////      ZI_PUR_REGS5.cgst,
      ////      ZI_PUR_REGS5.cgst_per,
      ////      ZI_PUR_REGS5.sgst,
      ////      ZI_PUR_REGS5.sgst_per,
      ////      ZI_PUR_REGS5.FRE_PRO,
      ////      ZI_PUR_REGS5.TDS_sec,
      ////      ZI_PUR_REGS5.inco_term,
      ////      ZI_PUR_REGS5.Payment_terms,
      ////      ZI_PUR_REGS5.MaterialTypeCategory,
      ////      ZI_PUR_REGS5.Unit_rate1,
      ////      @Semantics.amount.currencyCode: 'CurrencyField'
      ////      cast( ZI_PUR_REGS1.inv_qty *  ZI_PUR_REGS5.Unit_rate1  as abap.curr(16,2) ) as base_price

}
**********************************************************************

@AbapCatalog.viewEnhancementCategory: [#NONE]
@AccessControl.authorizationCheck: #NOT_REQUIRED
@EndUserText.label: 'Purchase Register View 6'
@Metadata.ignorePropagatedAnnotations: true
@ObjectModel.usageType:{
    serviceQuality: #X,
    sizeCategory: #S,
    dataClass: #MIXED
}
define view entity ZI_PUR_REGS6
  as select distinct from ZI_BSET_TAB as BSET

    left outer join       ZI_BSET_TAB as cgst    on  cgst.Belnr = BSET.Belnr
                                                 and cgst.Gjahr = BSET.Gjahr
                                                 and cgst.Ktosl = 'JIC'
                                                 and cgst.Buzei = BSET.Buzei
    left outer join       ZI_BSET_TAB as Igst    on  Igst.Belnr = BSET.Belnr
                                                 and Igst.Gjahr = BSET.Gjahr
                                                 and Igst.Ktosl = 'JIS'
                                                 and Igst.Buzei = BSET.Buzei
  //
    left outer join       ZI_BSET_TAB as Sgst    on  Sgst.Belnr = BSET.Belnr
                                                 and Sgst.Gjahr = BSET.Gjahr
                                                 and Sgst.Ktosl = 'JII'
                                                 and Sgst.Buzei = BSET.Buzei

    left outer join       ZI_BSET_TAB as bsettab on  bsettab.Belnr = BSET.Belnr
                                                 and bsettab.Gjahr = BSET.Gjahr
    //                                                    and Sgst.Ktosl = 'JII'
                                                 and bsettab.Buzei = BSET.Buzei
{

  key BSET.Bukrs,
  key BSET.Belnr,
  key BSET.Gjahr,
  key BSET.Buzei,
  key BSET.Bukrs1,
      BSET.Waers,
      BSET.Ktosl,
      @Semantics.amount.currencyCode : 'Waers'
      cgst.H2STE as CGST,
      @Semantics.amount.currencyCode : 'Waers'
      cgst.Kbetr as CGST_PER,
      @Semantics.amount.currencyCode : 'Waers'
      Sgst.H2STE as SGST,
      @Semantics.amount.currencyCode : 'Waers'
      Sgst.Kbetr as SGST_PER,
      @Semantics.amount.currencyCode : 'Waers'
      Igst.H2STE as IGST,
      @Semantics.amount.currencyCode : 'Waers'
      Igst.Kbetr as IGST_PER,
      case
            when bsettab.Ktosl = 'JRC' or bsettab.Ktosl = 'JRS' or bsettab.Ktosl = 'JRI' or bsettab.Ktosl = 'JRU'
            then 'Yes'
            else 'No'
        end      as isreversecharge

}

//where
//     BSET.Ktosl = 'JIC'
//  or BSET.Ktosl = 'JIS'
//  or BSET.Ktosl = 'JII'
*************************************************************************************

@AbapCatalog.viewEnhancementCategory: [#NONE]
@AccessControl.authorizationCheck: #NOT_REQUIRED
@EndUserText.label: 'FInal Enitiy Purchase register'
@Metadata.ignorePropagatedAnnotations: true
@ObjectModel.usageType:{
    serviceQuality: #X,
    sizeCategory: #S,
    dataClass: #MIXED
}
define view entity zi_pur_reg_fin 
 as select  from ZI_PUR_REG_t2  as Tab
// left outer join ZI_PUR_REG1_t2 as tab1 on tab1.Supplier_no1 = Tab.Supplier_no 
   
{

key SourceLedger,
key CompanyCode,
key FiscalYear,
key AccountingDocument,
key LedgerGLLineItem,
//key Ledger,
Supplier_no,
Suppliername,
Plant,
Pono,
Podate,
Mon_no,
MONTH_NAME,
region,
Description
////key tab1.SourceLedger,
////key tab1.CompanyCode,
////key tab1.FiscalYear,
////key tab1.AccountingDocument,
////key tab1.LedgerGLLineItem,
////key tab1.Ledger,
//key Tab.SourceLedger,
//key Tab.CompanyCode,
//key Tab.FiscalYear,
//key Tab.AccountingDocument,
//key Tab.LedgerGLLineItem,
//key Tab.Ledger,
//Tab.Supplier_no,
//Tab.Suppliername,
//Tab.Plant,
//Tab.Pono,
//Tab.Podate,
//Tab.Mon_no,
//Tab.MONTH_NAME,
//Tab.region,
//Tab.Description,
//tab1.Supplier_no1,
////tab1.Suppliername,
//tab1.gst,
//tab1.Ven_leg_name,
//tab1.Sup_inv,
//tab1.Sup_invdat,
//tab1.sap_inv,
//tab1.Post_dat,
//tab1.item_no,
//tab1.Item_des,
//tab1.Grn_Document,
//tab1.Grn_Post_date,
//tab1.Inv_doc_type,
//tab1.Unit_of_mea,
//  @Semantics.quantity.unitOfMeasure: 'MaterialBaseUnit'
//tab1.Grn_Qty,
//tab1.MaterialBaseUnit

      }
*******************************************************************************************************

@AbapCatalog.viewEnhancementCategory: [#NONE]
@AccessControl.authorizationCheck: #NOT_REQUIRED
@EndUserText.label: 'Purchase Register IGST'
@Metadata.ignorePropagatedAnnotations: true
@ObjectModel.usageType:{
    serviceQuality: #X,
    sizeCategory: #S,
    dataClass: #MIXED
}
define view entity zi_pur_reg_igst
  as select from ICA_MatchingJournalEntryItem
{
  key CompanyCode,
  key FiscalYear,
  key AccountingDocument,
  key LedgerGLLineItem,
      ReferenceDocument,
      ReferenceDocumentItem,
      Supplier,
      CompanyCodeCurrency as CurrencyField,
      @Semantics.amount.currencyCode: 'CurrencyField'
      AmountInCompanyCodeCurrency,
      FinancialAccountType,
      TransactionTypeDetermination


}

where
      ReferenceDocumentItem     <> '000000'
  and GLBusinessTransactionType =  'RMRP'
  and SourceLedger              =  '0L'
****************************************************************************

@AbapCatalog.viewEnhancementCategory: [#NONE]
@AccessControl.authorizationCheck: #NOT_REQUIRED
@EndUserText.label: 'Purchase Register Report'
//@Metadata.ignorePropagatedAnnotations: true
@ObjectModel.usageType:{
    serviceQuality: #X,
    sizeCategory: #S,
    dataClass: #MIXED
}
define view entity ZI_PUR_REG_t2
  as select from    ICA_MatchingJournalEntryItem as Acdoca
    left outer join I_Supplier                   as lfa1  on lfa1.Supplier = Acdoca.Supplier
  //                                                  and Acdoca.FinancialAccountType = 'K'
    left outer join I_PurchasingDocument         as ekko  on ekko.PurchasingDocument = Acdoca.PurchasingDocument
    left outer join I_CalendarMonthText          as T247  on  T247.CalendarMonth = substring(
      cast(
        ekko.CreationDate                        as abap.char(
                                 8
                               )
      ), 5, 2
    )

                                                          and T247.Language      = $session.system_language
    left outer join I_RegionText                 as t005s on  t005s.Region   = lfa1.Region
                                                          and t005s.Country  = 'IN'
                                                          and t005s.Language = 'E'
{
  key Acdoca.SourceLedger,
  key Acdoca.CompanyCode,
  key Acdoca.FiscalYear,
  key Acdoca.AccountingDocument,
  key Acdoca.LedgerGLLineItem,
      Acdoca.Supplier               as Supplier_no,
      lfa1.SupplierName             as Suppliername,
      Acdoca.Plant                  as Plant,
      Acdoca.PurchasingDocument     as Pono,
      Acdoca.PurchasingDocumentItem as Pono_item, //added future
      ekko.CreationDate             as Podate,
      T247.CalendarMonth            as Mon_no,
      T247.CalendarMonthName        as MONTH_NAME,
      lfa1.Region                   as region,
      t005s.RegionName              as Description,


      lfa1.BusinessPartnerName2     as Ven_leg_name,
      Acdoca.Product                as acdoca_Material,
      Acdoca.AccountingDocument     as acdoca_AccountingDocument,

      Acdoca.ReferenceDocument      as Sup_inv,
      Acdoca.DocumentDate           as Sup_invdat,
      Acdoca.AccountingDocument     as sap_inv,
      Acdoca.PostingDate            as Post_dat,
      Acdoca.Product                as item_no,

      Acdoca.AccountingDocumentType as Inv_doc_type,
      Acdoca.ValuationArea          as acdoca_valu_area,
      Acdoca.ReferenceDocument      as Acdoca_ref_doc,
      Acdoca.ReferenceDocumentItem  as awitem,
      Acdoca.FinancialAccountType   as koart


}
//where
//     Acdoca.FinancialAccountType = 'K'
//  or Acdoca.FinancialAccountType = 'M'
******************************************************************************

@AccessControl.authorizationCheck: #NOT_REQUIRED
@EndUserText.label: 'Purchase Root View'
@Metadata.ignorePropagatedAnnotations: true
define root view entity zi_pur_root
  as select from ZI_PUR_REG_t2  as Tab
   
{
    key SourceLedger,
    key CompanyCode,
    key FiscalYear,
    key AccountingDocument,
    key LedgerGLLineItem,
//    key Ledger,
    Supplier_no,
    Suppliername,
    Plant,
    Pono,
    Podate,
    Mon_no,
    MONTH_NAME,
    region,
    Description,
    Ven_leg_name

}
***********************************************************

@AccessControl.authorizationCheck: #NOT_REQUIRED
@EndUserText.label: 'Root View pur'
@Metadata.ignorePropagatedAnnotations: true
define root view entity zi_pur_rootview as select from ZI_PUR_REG3_T2
{
    key SourceLedger,
    key CompanyCode,
    key FiscalYear,
    key AccountingDocument,
    key LedgerGLLineItem
   
}
************************************************************

@AbapCatalog.viewEnhancementCategory: [#NONE]
@AccessControl.authorizationCheck: #NOT_REQUIRED
@EndUserText.label: 'View for Rseg'
@Metadata.ignorePropagatedAnnotations: true
@ObjectModel.usageType:{
    serviceQuality: #X,
    sizeCategory: #S,
    dataClass: #MIXED
}
define view entity ZI_REG_T2
  as select from rseg
{
  key belnr                                   as Belnr,
  key gjahr                                   as Gjahr,
  key buzei                                   as Buzei,
      cast(
              lpad(
                cast( buzei as abap.char(4) ),
                6, '0'
              ) as abap.numc(6)
            )                                 as BUZEI6,
      ebeln                                   as Ebeln,
      ebelp                                   as Ebelp,
      zekkn                                   as Zekkn,
      matnr                                   as Matnr,
      bwkey                                   as Bwkey,
      bwtar                                   as Bwtar,
      bukrs                                   as Bukrs,
      werks                                   as Werks,

      //    wrbtr as Wrbtr,
      shkzg                                   as Shkzg,
      mwskz                                   as Mwskz,
      txjcd                                   as Txjcd,
      @Semantics.quantity.unitOfMeasure: 'Bstme'
      menge                                   as Menge,
      bstme                                   as Bstme,
      //    bpmng as Bpmng,
      bprme                                   as Bprme,
      //    lbkum as Lbkum,
      //    vrkum as Vrkum,
      meins                                   as Meins,
      pstyp                                   as Pstyp,
      knttp                                   as Knttp,
      bklas                                   as Bklas,
      erekz                                   as Erekz,
      exkbe                                   as Exkbe,
      xekbz                                   as Xekbz,
      tbtkz                                   as Tbtkz,
      spgrp                                   as Spgrp,
      spgrm                                   as Spgrm,
      spgrt                                   as Spgrt,
      spgrg                                   as Spgrg,
      spgrv                                   as Spgrv,
      spgrq                                   as Spgrq,
      spgrs                                   as Spgrs,
      spgrc                                   as Spgrc,
      spgrext                                 as Spgrext,
      bustw                                   as Bustw,
      xblnr                                   as Xblnr,
      xrueb                                   as Xrueb,
      //    bnkan as Bnkan,
      kschl                                   as Kschl,
      //    salk3 as Salk3,
      //    vmsal as Vmsal,
      xlifo                                   as Xlifo,
      lfbnr                                   as Lfbnr,
      lfgja                                   as Lfgja,
      lfpos                                   as Lfpos,
      matbf                                   as Matbf,
      //    rbmng as Rbmng,
      //    bprbm as Bprbm,
      //    rbwwr as Rbwwr,
      lfehl                                   as Lfehl,
      gricd                                   as Gricd,
      grirg                                   as Grirg,
      gityp                                   as Gityp,
      packno                                  as Packno,
      introw                                  as Introw,
      sgtxt                                   as Sgtxt,
      xskrl                                   as Xskrl,
      kzmek                                   as Kzmek,
      mrmok                                   as Mrmok,
      stunr                                   as Stunr,
      zaehk                                   as Zaehk,
      //    stock_posting as StockPosting,
      //    stock_posting_pp as StockPostingPp,
      //    stock_posting_py as StockPostingPy,
      werec                                   as Werec,
      lifnr                                   as Lifnr,
      frbnr                                   as Frbnr,
      xhistma                                 as Xhistma,
      complaint_reason                        as ComplaintReason,
      //    retamt_fc as RetamtFc,
      retpc                                   as Retpc,
      retduedt                                as Retduedt,
      xrettaxnet                              as Xrettaxnet,
      re_account                              as ReAccount,
      erp_contract_id                         as ErpContractId,
      erp_contract_itm                        as ErpContractItm,
      srm_contract_id                         as SrmContractId,
      srm_contract_itm                        as SrmContractItm,
      cont_pstyp                              as ContPstyp,
      srvmapkey                               as Srvmapkey,
      charg                                   as Charg,
      inv_itm_origin                          as InvItmOrigin,
      invrel                                  as Invrel,
      xdinv                                   as Xdinv,
      //    diff_amount as DiffAmount,
      xcprf                                   as Xcprf,
      producttype                             as Producttype,
      gr_by_ses                               as GrBySes,
      node_key                                as NodeKey,
      parent_key                              as ParentKey,
      root_key                                as RootKey,
      dummy_mmiv_si_s_item_eew_ps             as DummyMmivSiSItemEewPs,
      enh_date1                               as EnhDate1,
      enh_date2                               as EnhDate2,
      enh_char1                               as EnhChar1,
      enh_char2                               as EnhChar2,
      enh_percent                             as EnhPercent,
      enh_numc1                               as EnhNumc1,
      //    /cwm/menge,
      //    /cwm/wemng,
      //    /cwm/remng,
      //    /cwm/bamng,
      /cwm/valum,
      txdat                                   as Txdat,
      txdat_from                              as TxdatFrom,
      tax_country                             as TaxCountry,
      vcm_chain_category                      as VcmChainCategory,
      t2ccode_crcy_conv_factor                as T2ccodeCrcyConvFactor,
      t2cntry_crcy_conv_factor                as T2cntryCrcyConvFactor,
      posint_vcm                              as PosintVcm,
      perop_beg_mm                            as PeropBegMm,
      perop_end_mm                            as PeropEndMm,
      /nfm/spgrk,
      efkor                                   as Efkor,
      fsh_season_year                         as FshSeasonYear,
      fsh_season                              as FshSeason,
      fsh_collection                          as FshCollection,
      fsh_theme                               as FshTheme,
      hsn_sac                                 as HsnSac,
      //      customs_val                 as CustomsVal,
      cast( customs_val as abap.dec( 13,2 ) ) as CustomsVal,
      licno                                   as Licno,
      zeile                                   as Zeile,
      sgt_scat                                as SgtScat,
      wrf_charstc1                            as WrfCharstc1,
      wrf_charstc2                            as WrfCharstc2,
      wrf_charstc3                            as WrfCharstc3
}

**********************************************************************************************

@AbapCatalog.viewEnhancementCategory: [#NONE]
@AccessControl.authorizationCheck: #NOT_REQUIRED
@EndUserText.label: 'View for T030'
@Metadata.ignorePropagatedAnnotations: true
@ObjectModel.usageType:{
    serviceQuality: #X,
    sizeCategory: #S,
    dataClass: #MIXED
}
define view entity ZI_T030_t2
  as select from t030
{
  key ktopl,
  key ktosl,
  key bwmod,
  key komok,
  key bklas,
      konts,
      konth
}




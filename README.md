<!DOCTYPE html>
<!-- saved from url=(0159)https://au-syd.dai.cloud.ibm.com/analytics/notebooks/v2/700c1023-d415-4a39-8aed-b3d03cb34c08/view?projectid=d926fe84-3ac4-4be5-bb02-38aafe0cd04c&context=cpdaas -->
<html class="html" lang="en"><head><meta http-equiv="Content-Type" content="text/html; charset=UTF-8"><title>price — shyam | IBM watsonx.ai Studio</title><meta http-equiv="X-UA-Compatible" content="IE=edge"><meta name="viewport" content="initial-scale=1.0, maximum-scale=1.0, user-scalable=0"><link rel="icon" type="image/svg+xml" sizes="any" href="https://au-syd.dai.cloud.ibm.com/graphics/favicon-32x32.svg?v=3.0.2"><link rel="stylesheet" href="./price — shyam _ IBM watsonx.ai Studio_files/nav-carbon10.aee29bc70576f28d647b.min.css"><link data-chunk="commonNav" rel="preload" as="script" href="./price — shyam _ IBM watsonx.ai Studio_files/nav.292457c12ab5afd9b996.min.js.download"><script type="text/javascript" async="true" src="./price — shyam _ IBM watsonx.ai Studio_files/walkme_e5295567d48743d68ad93f178214a8ea_https.js.download" crossorigin="" integrity=""></script><script type="text/javascript" src="./price — shyam _ IBM watsonx.ai Studio_files/commons.59560acdd69ed701c941.js.gz" async="" status="loaded"></script><script type="text/javascript" src="./price — shyam _ IBM watsonx.ai Studio_files/walkme.dynamic.js.gz" async="" status="loaded"></script><script type="text/javascript" src="./price — shyam _ IBM watsonx.ai Studio_files/controller.js.download" async="" defer=""></script><script type="text/javascript" async="" src="./price — shyam _ IBM watsonx.ai Studio_files/analytics.min.js.download"></script><script type="text/javascript" src="./price — shyam _ IBM watsonx.ai Studio_files/purify.3.2.6.min.c05dbd79ed6c927dd2fb.js.download"></script><script type="text/javascript" src="./price — shyam _ IBM watsonx.ai Studio_files/intl-messageformat.7.8.2.min.eb8d0a623b9b90d792bd.js.download"></script><script>
							(function(s,t,a,n){s[t]||(s[t]=a,n=s[a]=function(){n.q.push(arguments)},
							n.q=[],n.v=2,n.l=1*new Date)})(window,"InstanaEumObject","ineum");
							ineum('reportingUrl', 'https://eum-orange-saas.instana.io');
							ineum('key', 'NVpwpdgHRtuYq6bzZMlaWw');
							ineum('trackSessions');
							ineum('meta', 'domain', 'au-syd.dai.cloud.ibm.com');
							ineum('meta', 'team', 'notebooks');
							ineum('meta', 'application', 'ws-notebooks-ui')</script><script defer="" crossorigin="anonymous" src="./price — shyam _ IBM watsonx.ai Studio_files/eum.min.js.download"></script><link rel="stylesheet" href="./price — shyam _ IBM watsonx.ai Studio_files/ax-common-react-components.65885b4ccafc2b944e62.css"><link rel="stylesheet" href="./price — shyam _ IBM watsonx.ai Studio_files/common.03d84fd7ea05193a3496.css"><link data-chunk="view-notebook" rel="stylesheet" href="./price — shyam _ IBM watsonx.ai Studio_files/view-notebook.2eff249a5debcdcb3ae0.css"><link data-chunk="view-notebook" rel="preload" as="style" href="./price — shyam _ IBM watsonx.ai Studio_files/view-notebook.2eff249a5debcdcb3ae0.css"><link data-chunk="view-notebook" rel="preload" as="script" href="./price — shyam _ IBM watsonx.ai Studio_files/view-notebook.2eff249a5debcdcb3ae0.js.download"><script id="mt_script_4534692446" async="true" class="walkme-to-remove" src="./price — shyam _ IBM watsonx.ai Studio_files/settings.txt"></script><script id="mt_script_453525189" async="true" class="walkme-to-remove" src="./price — shyam _ IBM watsonx.ai Studio_files/wmjQuery360.js.download"></script><link href="./price — shyam _ IBM watsonx.ai Studio_files/prelib-plugin-1ab0dd42-aa5d-3827-9dfa-4f6d22102972.js.download" rel="preload" as="script" id="wm_link0"><link href="./price — shyam _ IBM watsonx.ai Studio_files/walkme_lib_20250327-153453-3e329757-1ea8d8ab.br.js.download" rel="preload" as="script" id="wm_link1"><link href="./price — shyam _ IBM watsonx.ai Studio_files/walkme_config_208ea469ad8c4323aa18f1704bb56816.js.download" rel="preload" as="script" id="wm_link2"><link href="https://cdn.walkme.com/ibm/users/e5295567d48743d68ad93f178214a8ea/data_208ea469ad8c4323aa18f1704bb56816.br.json" rel="preload" as="fetch" crossorigin="" id="wm_link3"><link href="https://papi.walkme.com/" rel="preconnect" id="wm_link4"><link href="https://playerserver.walkme.com/" rel="preconnect" id="wm_link5"><script id="mt_script_453548476" async="true" class="walkme-to-remove" src="./price — shyam _ IBM watsonx.ai Studio_files/prelib-plugin-1ab0dd42-aa5d-3827-9dfa-4f6d22102972.js.download"></script><script id="mt_script_4535723997" async="true" class="walkme-to-remove" src="./price — shyam _ IBM watsonx.ai Studio_files/walkme_lib_20250327-153453-3e329757-1ea8d8ab.br.js.download"></script><script type="module" src="./price — shyam _ IBM watsonx.ai Studio_files/controller-ddmUMWvp.js.download" crossorigin="anonymous" async="true" defer="true"></script><script async="" src="./price — shyam _ IBM watsonx.ai Studio_files/walkme_config_208ea469ad8c4323aa18f1704bb56816.js.download" id="mt_script_4536407358" class="walkme-to-remove"></script><script async="" src="./price — shyam _ IBM watsonx.ai Studio_files/insights_configuration_020c53c486ce42e4b1dd5feb7bd98e3f.js.download" id="mt_script_4537176416" class="walkme-to-remove"></script><script charset="utf-8" src="./price — shyam _ IBM watsonx.ai Studio_files/1.845aa728.walkme_lib.js.download" class="walkme-to-remove"></script><script charset="utf-8" src="./price — shyam _ IBM watsonx.ai Studio_files/12.5f96b8f5.walkme_lib.js.download" class="walkme-to-remove"></script><script async="" src="./price — shyam _ IBM watsonx.ai Studio_files/main.js.download" id="mt_script_4539508257" class="walkme-to-remove"></script><script charset="utf-8" src="./price — shyam _ IBM watsonx.ai Studio_files/29.e89b9450.walkme_lib.js.download" class="walkme-to-remove"></script><script charset="utf-8" src="./price — shyam _ IBM watsonx.ai Studio_files/18.556d9769.walkme_lib.js.download" class="walkme-to-remove"></script><script charset="utf-8" src="./price — shyam _ IBM watsonx.ai Studio_files/23.99f45f4f.walkme_lib.js.download" class="walkme-to-remove"></script><script charset="utf-8" src="./price — shyam _ IBM watsonx.ai Studio_files/52.8260a1c6.walkme_lib.js.download" class="walkme-to-remove"></script><script charset="utf-8" src="./price — shyam _ IBM watsonx.ai Studio_files/60.3d706abf.walkme_lib.js.download" class="walkme-to-remove"></script><script charset="utf-8" src="./price — shyam _ IBM watsonx.ai Studio_files/36.93176964.walkme_lib.js.download" class="walkme-to-remove"></script><script async="" src="./price — shyam _ IBM watsonx.ai Studio_files/data_lang-en.js.download" id="mt_script_4540205386" class="walkme-to-remove"></script><script async="" src="./price — shyam _ IBM watsonx.ai Studio_files/data.js.download" id="mt_script_4543225222" class="walkme-to-remove"></script><style type="text/css" class="walkme-to-remove" id="walkme-custom-css">.custom-launcher-312245 {
	font-weight: normal;
	font-style: normal;
	line-height: normal;
	text-decoration: none;
	font-size: 14px;
	font-family: "walkme-notosans";
	color: transparent;
	background-color: transparent;
	border-color: transparent;
	border-radius: 8px;
	border-width: 0px;
	border-style: solid;
	padding-top: 10px;
	padding-right: 12px;
	padding-bottom: 10px;
	padding-left: 12px;
}.custom-launcher-312245:hover {
	color: transparent;
	background-color: transparent;
	border-color: transparent;
	font-weight: normal;
	font-style: normal;
	text-decoration: none;
	box-shadow: none;
}.custom-launcher-312245:active {
	color: transparent;
	background-color: transparent;
	border-color: transparent;
	font-weight: normal;
	font-style: normal;
	text-decoration: none;
}.custom-launcher-345536 {
	font-weight: normal;
	font-style: normal;
	line-height: normal;
	text-decoration: none;
	font-size: 14px;
	font-family: "walkme-opensans";
	color: #ffffff;
	background-color: #000000;
	border-color: #E9ECF2;
	border-radius: 8px;
	border-width: 1px;
	border-style: solid;
	padding-top: 10px;
	padding-right: 12px;
	padding-bottom: 10px;
	padding-left: 12px;
	box-shadow: rgba(42, 89, 138, 0.25) 0px 2px 12px 0px;
}.custom-launcher-345536:hover {
	color: #1175E0;
	background-color: #ffffff;
	border-color: #E9ECF2;
	font-weight: normal;
	font-style: normal;
	text-decoration: none;
	box-shadow: none;
}.custom-launcher-345536:active {
	color: #46587D;
	background-color: #ffffff;
	border-color: #E9ECF2;
}.custom-launcher-374434 {
	font-weight: normal;
	font-style: normal;
	line-height: normal;
	text-decoration: none;
	font-size: 14px;
	font-family: "walkme-notosans";
	color: #ffffff;
	background-color: #161616;
	border-color: #161616;
	border-radius: 8px;
	border-width: 1px;
	border-style: solid;
	padding-top: 10px;
	padding-right: 12px;
	padding-bottom: 10px;
	padding-left: 12px;
	box-shadow: rgba(22,22,22,0.25) 0px 2px 12px 0px;
}.custom-launcher-374434:hover {
	color: #1175E0;
	background-color: #ffffff;
	border-color: #E9ECF2;
	font-weight: normal;
	font-style: normal;
	text-decoration: none;
	box-shadow: none;
}.custom-launcher-374434:active {
	color: #46587D;
	background-color: #ffffff;
	border-color: #E9ECF2;
}.custom-launcher-420305 {
	font-weight: Normal;
	font-style: Normal;
	line-height: Normal;
	text-decoration: None;
	font-size: 14px;
	font-family: "walkme-notosans";
	color: transparent;
	background-color: transparent;
	border-color: transparent;
	border-radius: 8px;
	border-width: 1px;
	border-style: Solid;
	padding-top: 10px;
	padding-right: 12px;
	padding-bottom: 10px;
	padding-left: 12px;
}.custom-launcher-420305:hover {
	color: #1175E0;
	background-color: #ffffff;
	border-color: #E9ECF2;
	font-weight: Normal;
	font-style: Normal;
	text-decoration: None;
	box-shadow: none;
}.custom-launcher-420305:active {
	color: #46587D;
	background-color: #ffffff;
	border-color: #E9ECF2;
}.custom-launcher-464086 {
	font-weight: normal;
	font-style: normal;
	line-height: normal;
	text-decoration: none;
	font-size: 14px;
	font-family: "walkme-notosans";
	color: #ffffff;
	background-color: #000000;
	border-color: #000000;
	border-radius: 8px;
	border-width: 1px;
	border-style: solid;
	padding-top: 10px;
	padding-right: 12px;
	padding-bottom: 10px;
	padding-left: 12px;
	box-shadow: rgba(0,0,0,0.25) 0px 2px 12px 0px;
}.custom-launcher-464086:hover {
	color: #ffffff;
	background-color: #000000;
	border-color: #000000;
	font-weight: normal;
	font-style: normal;
	text-decoration: none;
	box-shadow: none;
}.custom-launcher-464086:active {
	color: #ffffff;
	background-color: #000000;
	border-color: #000000;
	font-weight: normal;
	font-style: normal;
	text-decoration: none;
}.custom-launcher-477018 {
	font-weight: Normal;
	font-style: Normal;
	line-height: Normal;
	text-decoration: None;
	font-size: 14px;
	font-family: "walkme-notosans";
	color: #46587d;
	background-color: #ffffff;
	border-color: #e9ecf2;
	border-radius: 8px;
	border-width: 1px;
	border-style: Solid;
	padding-top: 10px;
	padding-right: 12px;
	padding-bottom: 10px;
	padding-left: 12px;
	box-shadow: Rgba(42, 89, 138, 0.25) 0px 2px 12px 0px;
}.custom-launcher-477018:hover {
	color: #1175e0;
	background-color: #ffffff;
	border-color: #e9ecf2;
	font-weight: Normal;
	font-style: Normal;
	text-decoration: None;
	box-shadow: None;
}.custom-launcher-477018:active {
	color: #46587d;
	background-color: #ffffff;
	border-color: #e9ecf2;
}.custom-launcher-564407 {
	font-weight: normal;
	font-style: normal;
	line-height: normal;
	text-decoration: none;
	font-size: 10px;
	font-family: "walkme-notosans";
	color: #ffffff;
	background-color: #1066E8;
	border-color: transparent;
	border-radius: 6px;
	border-width: 1px;
	border-style: solid;
	padding-top: 0px;
	padding-right: 10px;
	padding-bottom: 0px;
	padding-left: 10px;
}.custom-launcher-564407:hover {
	color: #1175E0;
	background-color: #ffffff;
	border-color: #E9ECF2;
	font-weight: normal;
	font-style: normal;
	text-decoration: none;
	box-shadow: none;
}.custom-launcher-564407:active {
	color: #46587D;
	background-color: #ffffff;
	border-color: #E9ECF2;
}.custom-launcher-564408 {
	font-weight: Normal;
	font-style: Normal;
	line-height: Normal;
	text-decoration: None;
	font-size: 14px;
	font-family: "walkme-notosans";
	color: #ffffff;
	background-color: #0e63e6;
	border-color: #e9ecf2;
	border-radius: 15px;
	border-width: 1px;
	border-style: Solid;
	padding-top: 4px;
	padding-right: 12px;
	padding-bottom: 4px;
	padding-left: 12px;
	box-shadow: Rgba(42, 89, 138, 0.25) 0px 2px 12px 0px;
}.custom-launcher-564408:hover {
	color: #1175e0;
	background-color: #ffffff;
	border-color: #e9ecf2;
	font-weight: Normal;
	font-style: Normal;
	text-decoration: None;
	box-shadow: None;
}.custom-launcher-564408:active {
	color: #46587d;
	background-color: #ffffff;
	border-color: #e9ecf2;
}.custom-launcher-564415 {
	font-weight: normal;
	font-style: normal;
	line-height: normal;
	text-decoration: none;
	font-size: 24px;
	font-family: "walkme-notosans";
	color: #115cfc;
	background-color: transparent;
	border-color: transparent;
	border-radius: 0px;
	border-width: 0px;
	border-style: solid;
	padding-top: 0px;
	padding-right: 0px;
	padding-bottom: 0px;
	padding-left: 0px;
}.custom-launcher-564415:hover {
	color: #115CFC;
	background-color: transparent;
	border-color: transparent;
	font-weight: normal;
	font-style: normal;
	text-decoration: none;
	box-shadow: none;
}.custom-launcher-564415:active {
	color: transparent;
	background-color: transparent;
	border-color: transparent;
	font-weight: normal;
	font-style: normal;
	text-decoration: none;
}.custom-launcher-999 { Font-weight: Normal; Font-style: Normal; Line-height: Normal; Text-decoration: None; Font-size: 14px; Font-family: "walkme-notosans"; Color: #46587d; Background-color: #ffffff; Border-color: #e9ecf2; Border-radius: 8px; Border-width: 1px; Border-style: Solid; Padding-top: 10px; Padding-right: 12px; Padding-bottom: 10px; Padding-left: 12px; Box-shadow: Rgba(42, 89, 138, 0.25) 0px 2px 12px 0px; }.custom-launcher-999:hover { Color: #1175e0; Background-color: #ffffff; Border-color: #e9ecf2; Font-weight: Normal; Font-style: Normal; Text-decoration: None; Box-shadow: None; }.custom-launcher-999:active { Color: #46587d; Background-color: #ffffff; Border-color: #e9ecf2; }/* WT Global Font Change -- START */
/* Place Global Font Here */
#walkme-menu *,
#walkme-player *,
.walkme-custom-balloon-outer-div *,
.wm-shoutout *,
.walkme-survey-balloon *,
.walkme-tooltip-outer-div *,
.walkme-icon-image-div.walkme-launcher-image-div * {
  font-family: 'IBM Plex Sans',ibm-plex-sans,'Helvetica Neue',Arial,sans-serif !important;
}
/* Menu Icon Font - Do Not Change */
#walkme-menu .walkme-deployable-icon,
#walkme-menu .walkme-icon-font, 
.walkme-menu.walkme-penguin * .walkme-icon-font,
#walkme-menu .walkme-icon,
#walkme-player .walkme-question-mark,
#walkme-player .walkme-arrow {
  font-family: 'walkme-widget-font' !important;
}
/* WT Global Font Change -- END */


/* Overlay Settings UX.LG -- START */
#walkme-popup-background,
#walkme-overlay-all,
#walkme-overlay {
  background-color: #161616 !important;
  opacity: 0.7 !important;
}
.walkme-custom-insideouter {
  background-color: #161616 !important;
}
.wm-insideouter-container {
  opacity: 0.7 !important;
}
/* Overlay Settings UX.LG -- END */

#walkme-overlay {
  background-color: #ffffff !important;
}

/* Custom Menu UX.LG -- START */
#walkme-menu {
  width: 578px !important;
  height: 642px !important;
}
#walkme-menu.walkme-no-tabs {
  height: 552px !important;
}
#walkme-menu.walkme-splash {
  position: fixed !important;
  top: 50% !important;
  left: 50% !important;
  transform: translate(-50%,-50%) !important;
}
#walkme-menu #walkme-main {
  background-color: #000000 !important;
  box-shadow: 0px 2px 6px 0px rgba(0, 0, 0, 0.5) !important;
  border: 1px solid #6f6f6f !important;
  border-radius: 0px !important;
  overflow: visible !important;
}
/* X */
#walkme-menu .walkme-menu-click-close {
  width: 48px !important;
  height: 48px !important;
  top: 0px !important;
  right: 0px !important;
  margin: 0px !important;
  padding: 0px !important;
  background-image: url(https://d2qhvajt3imc89.cloudfront.net/customers/IBM/Carbon_Templates/Shoutouts/IBM-Carbon_Shoutout-X.svg) !important;
  background-repeat: no-repeat !important;
  background-size: 10px !important;
  background-position: center !important;
}
#walkme-menu .walkme-menu-click-close:hover {
  width: 47px !important;
  height: 47px !important;
  top: 1px !important;
  right: 1px !important;
  background-image: url(https://d2qhvajt3imc89.cloudfront.net/customers/IBM/Carbon_Templates/Balloons/IBM-Carbon_Balloon-X-Hover.svg) !important;
  background-size: 48px !important;
  background-position: bottom left !important;
}
#walkme-menu .walkme-menu-click-close:focus {
  background-image: url(https://d2qhvajt3imc89.cloudfront.net/customers/IBM/Carbon_Templates/Menu/IBM-Carbon_Menu-X-Focus.svg) !important;
  background-size: 48px !important;
  outline: none !important;
}
#walkme-menu .walkme-menu-click-close:before {
  display: none !important;
}
/* Language Dropdown */
#walkme-menu #walkme-languages {
  position: absolute !important;
  bottom: 0px !important;
  right: 0px !important;
  margin: 16px !important;
  z-index: 2147483648 !important;
}
#walkme-menu #walkme-current-language {
  margin: 0px !important;
  font-size: 14px !important;
  font-weight: 400 !important;
  color: #c6c6c6 !important;
}
#walkme-menu .walkme-languages-arrow {
  color: #c6c6c6 !important;
}
#walkme-menu #walkme-languages-dropdown-data {
  margin-top: -12px !important;
}
#walkme-menu #walkme-languages-dropdown-data:before {
  border-color: transparent transparent #3d3d3d !important;
}
#walkme-menu #walkme-languages-dropdown-data:after {
  border-color: transparent transparent #282828 !important;
}
#walkme-menu #walkme-languages-dropdown {
  background-color: #282828 !important;
  border: 1px solid #3d3d3d !important;
  border-radius: 0px !important;
}
#walkme-menu #walkme-languages-dropdown .walkme-language {
  font-size: 14px !important;
  font-weight: 400 !important;
  color: #c6c6c6 !important;
}
#walkme-menu #walkme-languages-dropdown .walkme-language:hover {
  background-color: transparent !important;
}
#walkme-menu #walkme-languages-dropdown .walkme-language.walkme-dropdown-selected,
#walkme-menu #walkme-languages-dropdown .walkme-language:active {
  background-color: transparent !important;
  font-weight: 400 !important;
  color: #ffffff !important;
}
#walkme-menu #walkme-languages-dropdown .walkme-language.walkme-dropdown-selected span {
  width: 16px !important;
  height: 16px !important;
  margin: -2px -6px 0px 0px !important;
  background-image: url(https://d2qhvajt3imc89.cloudfront.net/customers/IBM/Carbon_Templates/Menu/IBM-Carbon_Menu-Complete.svg) !important;
  background-repeat: no-repeat !important;
  background-size: 16px !important;
  background-position: center !important;
}
#walkme-menu #walkme-languages-dropdown .walkme-language.walkme-dropdown-selected span:before {
  display: none !important;
}
/* Title */
#walkme-menu #walkme-title {
  height: auto !important;
  margin: 16px 48px 0px 16px !important;
  font-size: 28px !important;
  font-weight: 400 !important;
  font-weight: normal !important;
  line-height: normal !important;
  white-space: normal !important;
  color: #f4f4f4 !important;
}
/* Tabs */
#walkme-menu #walkme-tabs-wrapper {
  position: static !important;
  top: 88px !important;
  padding: 0px !important;
}
#walkme-menu #walkme-tabs {
  height: 40px !important;
  margin: 48px 16px 0px !important;
  border: none !important;
}
#walkme-menu .walkme-tab-button {
  height: 40px !important;
  padding: 0px 0px 0px 16px !important;
  box-sizing: border-box !important;
  background-color: transparent !important;
  border-top: none !important;
  border-bottom: 2px solid #525252 !important;
  border-right: none !important;
  text-align: left !important;
}
#walkme-menu .walkme-tab-button:hover {
  border-bottom-color: #6F6F6F !important;
}
#walkme-menu .walkme-tab-button:focus {
  padding-left: 14px !important;
  border: 2px solid #ffffff !important;
  box-sizing: border-box !important;
  outline: none !important;
}
#walkme-menu .walkme-tab-button.walkme-tab-button-selected {
  border-bottom-color: #a6c8ff !important;
}
#walkme-menu .walkme-tab-button.walkme-tab-button-selected:focus {
  border-bottom-color: #ffffff !important;
}
#walkme-menu .walkme-tab-button .walkme-tab-button-image {
  display: none !important;
}
#walkme-menu .walkme-tab-button .walkme-tab-button-text {
  padding: 0px !important;
  font-size: 14px !important;
  font-weight: 400 !important;
  line-height: 40px !important;
  color: #c6c6c6 !important;
}
#walkme-menu .walkme-tab-button:hover .walkme-tab-button-text {
  color: #ffffff !important;
}
#walkme-menu .walkme-tab-button:focus .walkme-tab-button-text {
  line-height: 36px !important;
}
#walkme-menu .walkme-tab-button.walkme-tab-button-selected .walkme-tab-button-text {
  font-weight: 600 !important;
  color: #ffffff !important;
}
/* search bar */
#walkme-menu .walkme-search-box-container {
  position: relative !important;
  margin: 24px 16px 0px !important;
}
#walkme-menu .walkme-search-box {
  width: 100% !important;
  height: 48px !important;
  margin: 0px !important;
  padding: 0px 0px 0px 48px !important;
  box-sizing: border-box !important;
  background-color: #262626 !important;
  border-top: 2px solid #262626 !important;
  border-bottom: 1px solid #6f6f6f !important;
  border-right: none !important;
  border-left: none !important;
  font-size: 14px !important;
  font-weight: 400 !important;
  line-height: 49px !important;
  color: #6f6f6f !important;
}
#walkme-menu .walkme-search-box:focus {
  color: #ffffff !important;
}
#walkme-menu .walkme-search-box::placeholder {
  color: #6f6f6f !important;
}
#walkme-menu .walkme-search-box.walkme-accessible-focus {
  padding-left: 46px !important;
  box-shadow: none !important;
  border: 2px solid #ffffff !important;
  line-height: 40px !important;
  color: #c6c6c6 !important;
}
.walkme-search-box.walkme-accessible-focus:focus {
  box-shadow: none !important;
}
#walkme-menu .walkme-search-box-button {
  width: auto !important;
  height: 48px !important;
  position: absolute !important;
  margin: 0px !important;
  padding: 0px !important;
  background-color: transparent !important;
}
#walkme-menu .walkme-search-box-button-image {
  width: 20px !important;
  height: 20px !important;
  margin: 14px !important;
  background-image: url(https://d2qhvajt3imc89.cloudfront.net/customers/IBM/Carbon_Templates/Menu/IBM-Carbon_Menu-Search.svg) !important;
  background-repeat: no-repeat !important;
  background-size: 18px !important;
  background-position: center !important;
}
#walkme-menu .walkme-search-box-button-image:before {
  display: none !important;
}
/* No Search Results */
#walkme-menu .walkme-search-results-list .walkme-no-results.walkme-message .walkme-icon {
  display: none !important;
}
#walkme-menu .walkme-search-results-list .walkme-no-results.walkme-message .walkme-text {
  margin: 32px 0px 0px 16px !important;
  text-align: left !important;
  font-size: 20px !important;
  font-weight: 400 !important;
  color: #ffffff !important;
} 
/* Progress Bar */
#walkme-menu #walkme-progress-bar {
  width: auto !important;
  height: 8px !important;
  margin: 24px 32px 40px !important;
  background-color: #393939 !important;
  border: none !important;
}
#walkme-menu #walkme-progress-bar .walkme-progress-bar-inner {
  height: 8px !important;
  background-color: #78A9FF !important;
}
#walkme-menu #walkme-progress-bar .walkme-progress-bar-text {
  margin: 0px 0px 0px !important;
  padding: 16px 0px 0px !important;
  text-align: left !important;
  font-size: 12px !important;
  font-weight: 400 !important;
  line-height: 16px !important;
  color: #c6c6c6 !important;
}
/* Deployables Container */
#walkme-menu .walkme-deployables-list,
#walkme-menu .walkme-search-results-list {
  width: calc(100% - 16px) !important;
  height: 384px !important;
  position: static !important;
  top: 88px !important;
  top: 112px !important;
  bottom: 40px !important;
  margin: 0px 0px 44px 16px !important;
  background-color: transparent !important;
  border: none !important;
}
#walkme-menu .walkme-deployables-list .walkme-jspContainer,
#walkme-menu .walkme-search-results-list .walkme-jspContainer {
  width: 100% !important;
  height: 386px !important;
}
#walkme-menu .walkme-deployables-list .walkme-jspPane,
#walkme-menu .walkme-search-results-list .walkme-jspPane {
  width: calc(100% - 16px) !important;
  margin-right: 16px !important;
}
#walkme-menu .walkme-tab.walkme-contains-task {
  border-top: 1px solid #393939 !important;
}
/* Deployables */
#walkme-menu .walkme-activatable {
  height: auto !important;
  min-height: 48px !important;
}
#walkme-menu .walkme-activatable,
#walkme-menu .walkme-category {
  background-color: transparent !important;
  border-bottom: 1px solid #393939 !important;
}
#walkme-menu .walkme-activatable:hover,
#walkme-menu .walkme-category > .walkme-deployable-row:hover {
  background-color: #393939 !important;
}
#walkme-menu .walkme-activatable:focus {
  outline: none !important;
}
#walkme-menu .walkme-deployable-row.walkme-accessible-activatable-focus,
#walkme-menu .walkme-activatable:focus > .walkme-deployable-row {
  outline: 2px solid #ffffff !important;
}
#walkme-menu .walkme-activatable .walkme-deployable-icon {
  display: none !important;
  float: right !important;
}
#walkme-menu .walkme-activatable .walkme-text {
  width: 500px !important;
  padding: 0px !important;
}
#walkme-menu .walkme-activatable .walkme-deployable-name {
  padding: 16px 0px 0px 16px !important;
  font-size: 14px !important;
  font-weight: 500 !important;
  line-height: normal !important;
  color: #C6C6C6 !important;
}
#walkme-menu .walkme-activatable.walkme-inactive .walkme-deployable-name,
#walkme-menu .walkme-activatable.walkme-inactive:hover .walkme-deployable-name {
  opacity: 0.5 !important;
  color: #f4f4f4 !important;
}
#walkme-menu .walkme-activatable:hover .walkme-deployable-name,
#walkme-menu .walkme-category > .walkme-deployable-row:hover .walkme-deployable-name {
  color: #ffffff !important;
}
#walkme-menu .walkme-activatable .walkme-description {
  display: block !important;
  margin: 8px 0px 0px !important;
  padding: 0px 0px 16px 16px !important;
  font-size: 14px !important;
  font-weight: normal !important;
  color: #c6c6c6 !important;
}
#walkme-menu .walkme-activatable .walkme-description:empty {
  margin: 0px !important;
}
#walkme-menu .walkme-activatable.walkme-task .walkme-deployable-icon {
  display: none !important;
  width: 32px !important;
  padding: 16px 0px 0px !important;
  background-image: url(https://d2qhvajt3imc89.cloudfront.net/customers/IBM/Carbon_Templates/Menu/IBM-Carbon_Menu-Complete.svg) !important;
  background-repeat: no-repeat !important;
  background-size: 16px !important;
  background-position: 0px 16px !important;
}
#walkme-menu .walkme-activatable.walkme-task.walkme-completed .walkme-deployable-icon {
  display: inline-block !important;
}
#walkme-menu .walkme-activatable.walkme-task.walkme-completed .walkme-deployable-name {
  text-decoration: none !important;
}
#walkme-menu .walkme-activatable.walkme-task .walkme-deployable-icon:before {
  content: '' !important;
}
#walkme-menu .walkme-activatable.walkme-task .walkme-text {
  width: 500px !important;
}
/* Categories */
#walkme-menu .walkme-category.walkme-opened {
  border-bottom: none !important;
}
#walkme-menu .walkme-category.walkme-opened > .walkme-deployable-row {
  border-bottom: 1px solid #393939 !important;
}
#walkme-menu .walkme-category:hover > .walkme-deployable-row {
  background-color: transparent !important;
}
#walkme-menu .walkme-category > .walkme-deployable-row .walkme-deployable-icon {
  width: 16px !important;
  height: 48px !important;
  margin: 0px 16px 0px 0px !important;
  padding: 0px !important;
  background-color: transparent !important;
  background-image: url(https://d2qhvajt3imc89.cloudfront.net/customers/IBM/Carbon_Templates/Menu/IBM-Carbon_Menu-Cat-Closed.svg) !important;
  background-repeat: no-repeat !important;
  background-size: 10px !important;
  background-position: center !important;
}
#walkme-menu .walkme-category.walkme-opened > .walkme-deployable-row .walkme-deployable-icon {
  background-image: url(https://d2qhvajt3imc89.cloudfront.net/customers/IBM/Carbon_Templates/Menu/IBM-Carbon_Menu-Cat-Open.svg) !important;
}
#walkme-menu .walkme-category .walkme-deployable-icon:before {
  display: none !important;
}
#walkme-menu .walkme-category > .walkme-deployable-row .walkme-text {
  margin: 0px !important;
  padding: 0px !important;
}
#walkme-menu .walkme-category > .walkme-deployable-row .walkme-deployable-name {
  padding: 0px 0px 0px 16px !important;
  font-size: 14px !important;
  font-weight: 600 !important;
  line-height: 48px !important;
  color: #f4f4f4 !important;
}
#walkme-menu .walkme-category .walkme-activatable {
  padding-left: 16px !important;
}
#walkme-menu .walkme-category .walkme-activatable.walkme-task .walkme-text {
  width: 480px !important;
}
/* Scroll Bar */
#walkme-menu .walkme-jspVerticalBar {
  width: 16px !important;
  background-color: transparent !important;
}
#walkme-menu .walkme-jspVerticalBar .walkme-jspTrack {
  background-color: transparent !important;
  border: none !important;
}
#walkme-menu .walkme-jspVerticalBar .walkme-jspTrack .walkme-jspDrag {
  width: 4px !important;
  margin: 0px 7px !important;
  background-color: #6f6f6f !important;
  border: none !important;
  border-radius: 2px !important;
}
/* Footer */
#walkme-menu #walkme-footer {
  display: none !important;
  width: 578px !important;
  height: 48px !important;
  margin: 0px !important;
  padding: 12px 16px !important;
  box-sizing: border-box !important;
  z-index: 1 !important;
}
/* Custom Menu UX.LG -- END */


/* Custom Widget Styles UX.LG -- START */
#walkme-player.walkme-mississippi.walkme-position-major-right {
  width: 42px !important;
  height: 0px !important;
  right: 0% !important;
  overflow: visible !important;
}
#walkme-player.walkme-mississippi.walkme-position-major-left {
  width: 42px !important;
  height: 0px !important;
  left: 0% !important;
  overflow: visible !important;
}
#walkme-player.walkme-mississippi.walkme-position-minor-center {
  left: 50% !important;
  transform: translate(-50%,0%) !important;
  margin-left: 0px !important;
}
#walkme-player.walkme-mississippi.walkme-position-major-right.walkme-position-minor-top,
#walkme-player.walkme-mississippi.walkme-position-major-left.walkme-position-minor-top {
  top: 100px !important;
}
#walkme-player.walkme-mississippi.walkme-position-major-right.walkme-position-minor-bottom,
#walkme-player.walkme-mississippi.walkme-position-major-left.walkme-position-minor-bottom{
  bottom: 100px !important;
}
#walkme-player.walkme-mississippi.walkme-position-major-right.walkme-position-minor-middle,
#walkme-player.walkme-mississippi.walkme-position-major-left.walkme-position-minor-middle {
  top: 50% !important;
  margin: 0px !important;
}
#walkme-player.walkme-mississippi.walkme-position-major-right .walkme-out-wrapper,
#walkme-player.walkme-mississippi.walkme-position-major-left .walkme-out-wrapper {
  width: 42px !important;
  height: 0px !important;
  position: relative !important;
}
#walkme-player.walkme-mississippi .walkme-in-wrapper {
  width: auto !important;
  height: 42px !important;
  box-sizing: border-box !important;
  background-color: #000000 !important;
  box-shadow: none !important;
  border: 1px solid #393939 !important;
  border-top: none !important;
  border-radius: 0px !important;
}
#walkme-player.walkme-mississippi .walkme-in-wrapper:hover {
  background-color: #393939 !important;
}
#walkme-player.walkme-mississippi .walkme-in-wrapper:hover {
  background-color: #393939 !important;
}
#walkme-player.walkme-mississippi .walkme-in-wrapper:active {
  background-color: #525252 !important;
  border-color: #525252 !important;
}
#walkme-player.walkme-mississippi:focus .walkme-in-wrapper,
#walkme-player.walkme-mississippi.walkme-accessible-focus .walkme-in-wrapper {
  background-color: #000000 !important;
  border: 2px solid #0f62fe !important;
}
#walkme-player.walkme-mississippi.walkme-position-major-right .walkme-in-wrapper,
#walkme-player.walkme-mississippi.walkme-position-major-left .walkme-in-wrapper {
  position: absolute !important;
}
#walkme-player.walkme-mississippi.walkme-position-major-right.walkme-position-minor-top .walkme-in-wrapper {
  top: -40px !important;
  right: 0px !important;
  transform: rotate(-90deg) !important;
  transform-origin: right bottom !important;
}
#walkme-player.walkme-mississippi.walkme-position-major-left.walkme-position-minor-top .walkme-in-wrapper {
  top: -42px !important;
  left: 0px !important;
  transform: rotate(90deg) !important;
  transform-origin: left bottom !important;
}
#walkme-player.walkme-mississippi.walkme-position-major-right.walkme-position-minor-middle .walkme-in-wrapper {
  position: fixed !important;
  top: 56% !important;
  right: 0px !important;
  transform: rotate(-90deg) translate(26%,0%) !important;
  transform-origin: right bottom !important;
  margin-top: -10% !important;
}
#walkme-player.walkme-mississippi.walkme-position-major-left.walkme-position-minor-middle .walkme-in-wrapper {
  position: fixed !important;
  top: 56% !important;
  left: 43px !important;
  transform: rotate(-90deg) translate(-76%,0%) !important;
  transform-origin: left bottom !important;
  margin-top: -10% !important;
}
#walkme-player.walkme-mississippi.walkme-position-major-right.walkme-position-minor-bottom .walkme-in-wrapper {
  top: -40px !important;
  right: 42px !important;
  transform: rotate(90deg) !important;
  transform-origin: 100% 100% !important;
}
#walkme-player.walkme-mississippi.walkme-position-major-left.walkme-position-minor-bottom .walkme-in-wrapper {
  top: -40px !important;
  right: 42px !important;
  transform: rotate(90deg) !important;
  transform-origin: 100% 100% !important;
}
#walkme-player.walkme-mississippi .walkme-title {
  width: auto !important;
  position: static !important;
  transform: none !important;
  padding-right: 16px !important;
  padding-left: 16px !important;
  line-height: 42px !important;
  color: #ffffff !important;
}
#walkme-player.walkme-mississippi.walkme-position-major-right.walkme-position-minor-top .walkme-title,
#walkme-player.walkme-mississippi.walkme-position-major-right.walkme-position-minor-middle .walkme-title,
#walkme-player.walkme-mississippi.walkme-position-major-left.walkme-position-minor-top .walkme-title,
#walkme-player.walkme-mississippi.walkme-position-major-left.walkme-position-minor-bottom .walkme-title {
  transform: rotate(180deg) !important;
}
#walkme-player.walkme-mississippi:focus .walkme-title,
#walkme-player.walkme-mississippi.walkme-accessible-focus .walkme-title {
  padding-right: 15px !important;
  padding-left: 15px !important;
  line-height: 38px !important;
}
#walkme-player.walkme-mississippi .walkme-bar,
#walkme-player.walkme-mississippi .walkme-arrow {
  display: none !important;
}
/* Custom Widget Styles UX.LG -- END */


/* Custom Launcher Styles UX.LG -- START */
div[class*=custom-launcher-1],
div[class*=custom-launcher-2],
div[class*=custom-launcher-3],
div[class*=custom-launcher-4],
div[class*=custom-launcher-5],
div[class*=custom-launcher-6],
div[class*=custom-launcher-7],
div[class*=custom-launcher-8],
div[class*=custom-launcher-9], {
  min-width: 80px !important;
  height: 40px !important;
  padding: 0px 16px !important;
  box-sizing: border-box !important;
  background-color: #000000 !important;
  box-shadow: none !important;
  border: 2px solid #393939 !important;
  border-radius: 0px !important;
}
div[class*=custom-launcher-1]:hover,
div[class*=custom-launcher-2]:hover,
div[class*=custom-launcher-3]:hover,
div[class*=custom-launcher-4]:hover,
div[class*=custom-launcher-5]:hover,
div[class*=custom-launcher-6]:hover,
div[class*=custom-launcher-7]:hover,
div[class*=custom-launcher-8]:hover,
div[class*=custom-launcher-9]:hover, {
  background-color: #393939 !important;
}
div[class*=custom-launcher-1]:active,not(.walkme-launcher-id-713298):active,
div[class*=custom-launcher-2]:active,not(.walkme-launcher-id-713298):active,
div[class*=custom-launcher-3]:active,not(.walkme-launcher-id-713298):active,
div[class*=custom-launcher-4]:active,not(.walkme-launcher-id-713298):active,
div[class*=custom-launcher-5]:active,not(.walkme-launcher-id-713298):active,
div[class*=custom-launcher-6]:active,not(.walkme-launcher-id-713298):active,
div[class*=custom-launcher-7]:active,not(.walkme-launcher-id-713298):active,
div[class*=custom-launcher-8]:active,not(.walkme-launcher-id-713298):active,
div[class*=custom-launcher-9]:activenot(.walkme-launcher-id-713298):active, {
  background-color: #525252 !important;
  border-color: #525252 !important;
  outline: none !important;
}
div[class*=custom-launcher-1]:focus,
div[class*=custom-launcher-1].walkme-accessible-focus,
div[class*=custom-launcher-2]:focus,
div[class*=custom-launcher-2].walkme-accessible-focus,
div[class*=custom-launcher-3]:focus,
div[class*=custom-launcher-3].walkme-accessible-focus,
div[class*=custom-launcher-4]:focus,
div[class*=custom-launcher-4].walkme-accessible-focus,
div[class*=custom-launcher-5]:focus,
div[class*=custom-launcher-5].walkme-accessible-focus,
div[class*=custom-launcher-6]:focus,
div[class*=custom-launcher-6].walkme-accessible-focus,
div[class*=custom-launcher-7]:focus,
div[class*=custom-launcher-7].walkme-accessible-focus,
div[class*=custom-launcher-8]:focus,
div[class*=custom-launcher-8].walkme-accessible-focus,
div[class*=custom-launcher-9]:focus,
div[class*=custom-launcher-9].walkme-accessible-focus {
  background-color: #000000 !important;
  border-color: #0f62fe !important;
  outline: none !important;
}
div[class*=custom-launcher-1].walkme-accessible-focus,
div[class*=custom-launcher-2].walkme-accessible-focus,
div[class*=custom-launcher-3].walkme-accessible-focus,
div[class*=custom-launcher-4].walkme-accessible-focus,
div[class*=custom-launcher-5].walkme-accessible-focus,
div[class*=custom-launcher-6].walkme-accessible-focus,
div[class*=custom-launcher-7].walkme-accessible-focus,
div[class*=custom-launcher-8].walkme-accessible-focus,
div[class*=custom-launcher-9].walkme-accessible-focus {
  outline: none !important;
}
div[class*=custom-launcher-1] *,
div[class*=custom-launcher-2] *,
div[class*=custom-launcher-3] *,
div[class*=custom-launcher-4] *,
div[class*=custom-launcher-5] *,
div[class*=custom-launcher-6] *,
div[class*=custom-launcher-7] *,
div[class*=custom-launcher-8] *,
div[class*=custom-launcher-9] * {
  font-family: ibm-plex-sans,"Helvetica Neue",Arial,sans-serif !important;
}
div[class*=custom-launcher-1] .walkme-launcher-image-div,
div[class*=custom-launcher-2] .walkme-launcher-image-div,
div[class*=custom-launcher-3] .walkme-launcher-image-div,
div[class*=custom-launcher-4] .walkme-launcher-image-div,
div[class*=custom-launcher-5] .walkme-launcher-image-div,
div[class*=custom-launcher-6] .walkme-launcher-image-div,
div[class*=custom-launcher-7] .walkme-launcher-image-div,
div[class*=custom-launcher-8] .walkme-launcher-image-div,
div[class*=custom-launcher-9] .walkme-launcher-image-div, {
  text-align: center !important;
  font-size: 14px !important;
  font-weight: 400 !important;
  line-height: 36px !important;
  color: #ffffff !important;
}
/* Custom Launcher Styles UX.LG -- END */


/* Custom Smart Tip Styles UX.LG -- START */
.walkme-tooltip-outer-div,
.walkme-tooltip-mid-div,
.walkme-tooltip-inner-div {
  border-radius: 2px !important;
}
.walkme-tooltip-mid-div {
  box-shadow: 0px 2px 6px 0px rgba(0, 0, 0, 0.5) !important;
}
.walkme-tooltip-inner-div {
  background-color: #000000 !important;
  border: 1px solid #6f6f6f !important;
}
.walkme-tooltip-top-div {
  background-color: transparent !important;
}
.walkme-tooltip-content {
  margin: 0px !important;
  padding: 16px !important;
  font-size: 14px !important;
  font-weight: 400 !important;
  line-height: normal !important;
  color: #f4f4f4 !important;
}
.walkme-tooltip-content b,
.walkme-tooltip-content * b {
  font-weight: 700 !important;
}
/* Arrow at the top of a balloon */
.walkme-tooltip-outer-div ~ .walkme-custom-tooltip-arrow-bottom.walkme-custom-tooltip-arrow-inner {
  margin: 0px 0px 0px -2px !important;
  border-width: 0px 7px 7px !important;
  border-color: -moz-use-text-color transparent #000000 !important;
  border-bottom-color: #000000 !important;
}
/* Arrow at the bottom of a balloon */
.walkme-custom-tooltip-arrow-top.walkme-custom-tooltip-arrow-inner {
  margin: 0px 0px 0px 5px !important;
  border-width: 6px 6px 0px !important;
  border-color: #000000 transparent -moz-use-text-color !important;
  border-top-color: #000000 !important;
}
/* Arrow on the left of a balloon */
.walkme-tooltip-outer-div ~ .walkme-custom-tooltip-arrow-right.walkme-custom-tooltip-arrow-inner {
  margin: -3px 0px 0px 5px !important;
  border-width: 9px 9px 9px 0px !important;
  border-color: transparent -moz-use-text-color transparent #000000 !important;
  border-right-color: #000000 !important;
}
/* Arrow on the right of a balloon */
.walkme-tooltip-outer-div ~ .walkme-custom-tooltip-arrow-left.walkme-custom-tooltip-arrow-inner {
  margin: -4px 0px 0px -8px !important;
  border-width: 8px 0px 8px 8px !important;
  border-color: transparent -moz-use-text-color transparent #000000  !important;
  border-left-color: #000000 !important;
}
/* arrow at the top of the Balloon outer fill color */
.walkme-tooltip-outer-div ~ .walkme-custom-tooltip-arrow-bottom.walkme-custom-tooltip-arrow-outer {
  margin-top: 1px !important;
  margin-left: -8px !important;
  padding: 4px 8px !important;
  background-image: url(https://d2qhvajt3imc89.cloudfront.net/customers/IBM/Carbon_Templates/Balloons/IBM-Carbon_Balloons-Arrow-Top2.svg) !important;
  background-repeat: no-repeat !important;
  background-size: 30px 24px !important;
  background-position: center top !important;
  overflow: visible !important;
  border-color: -moz-use-text-color transparent transparent !important;
  border-bottom-color: transparent !important;
  overflow: visible !important;
}
/* arrow at the bottom of the Balloon outer fill color */
.walkme-tooltip-outer-div ~ .walkme-custom-tooltip-arrow-top.walkme-custom-tooltip-arrow-outer {
  margin-top: -16px !important;
  margin-left: -8px !important;
  padding: 8px !important;
  background-image: url(https://d2qhvajt3imc89.cloudfront.net/customers/IBM/Carbon_Templates/Balloons/IBM-Carbon_Balloons-Arrow-Bottom2.svg) !important;
  background-repeat: no-repeat !important;
  background-position: center !important;
  background-size: 30px 24px !important;
  overflow: visible !important;
  border-color: transparent transparent -moz-use-text-color !important;
  border-top-color: transparent !important;
  overflow: visible !important;
}
/* arrow at the right of the Balloon outer fill color */
.walkme-tooltip-outer-div ~ .walkme-custom-tooltip-arrow-left.walkme-custom-tooltip-arrow-outer {
  margin-top: -2px !important;
  margin-left: -18px !important;
  padding: 4px 8px !important;
  background-image: url(https://d2qhvajt3imc89.cloudfront.net/customers/IBM/Carbon_Templates/Balloons/IBM-Carbon_Balloons-Arrow-Left2.svg) !important;
  background-repeat: no-repeat !important;
  background-position: center !important;
  background-size: 24px 30px !important;
  border-color: transparent -moz-use-text-color transparent transparent !important;
  border-left-color: transparent !important;
  overflow: visible !important;
}
/* arrow at the left of the Balloon outer fill color */
.walkme-tooltip-outer-div ~ .walkme-custom-tooltip-arrow-right.walkme-custom-tooltip-arrow-outer {
  margin-top: -2px !important;
  margin-left: 2px !important;
  padding: 4px 8px !important;
  background-image: url(https://d2qhvajt3imc89.cloudfront.net/customers/IBM/Carbon_Templates/Balloons/IBM-Carbon_Balloons-Arrow-Right2.svg) !important;
  background-repeat: no-repeat !important;
  background-position: center !important;
  background-size: 24px 30px !important;
  border-color: transparent -moz-use-text-color transparent transparent !important;
  border-right-color: transparent !important;
  overflow: visible !important;
}
/* Spacing */
.walkme-tooltip-outer-div.walkme-custom-position-top {
  margin-top: -8px !important
}
.walkme-tooltip-outer-div.walkme-custom-position-top ~ .walkme-custom-tooltip-arrow {
  margin-top: -16px !important;
  margin-left: -9px !important;
}
.walkme-tooltip-outer-div.walkme-custom-position-bottom {
  margin-top: 8px !important
}
.walkme-tooltip-outer-div.walkme-custom-position-bottom ~ .walkme-custom-tooltip-arrow {
  margin-top: 1px !important;
  margin-left: -9px !important;
}
.walkme-tooltip-outer-div.walkme-custom-position-bottom ~ .walkme-custom-tooltip-arrow.walkme-custom-tooltip-arrow-inner {
  margin-top: 5px !important;
  margin-left: -3px !important;
}
.walkme-tooltip-outer-div.walkme-custom-position-right {
  margin-left: 8px !important
}
.walkme-tooltip-outer-div.walkme-custom-position-right ~ .walkme-custom-tooltip-arrow {
  margin-top: -2px !important;
  margin-left: 2px !important;
}
.walkme-tooltip-outer-div.walkme-custom-position-right ~ .walkme-custom-tooltip-arrow.walkme-custom-tooltip-arrow-inner {
  margin-top: -3px !important;
  margin-left: 5px !important;
  border-width: 8px 7px 8px 0px !important;
}
.walkme-tooltip-outer-div.walkme-custom-position-left {
  margin-left: -8px !important
}
.walkme-tooltip-outer-div.walkme-custom-position-left ~ .walkme-custom-tooltip-arrow {
  margin-top: -3px !important;
  margin-left: -18px !important;
}
.walkme-tooltip-outer-div.walkme-custom-position-left ~ .walkme-custom-tooltip-arrow.walkme-custom-tooltip-arrow-inner {
  margin-top: -5px !important;
  margin-left: -8px !important;
  border-width: 9px 0px 8px 9px !important;
}
/* Custom Smart Tip Styles UX.LG -- END */


/* Custom Survey Styles UX.LG -- START */
.walkme-survey-balloon {
  min-width: 640px !important;
  height: auto !important;
  position: fixed !important;
  top: 50% !important;
  left: 50% !important;
  transform: translate(-50%,-50%) !important;
}
.walkme-survey-balloon,
.walkme-survey-balloon .walkme-custom-balloon-mid-div,
.walkme-survey-balloon .walkme-custom-balloon-inner-div {
  border-radius: 0px !important;
}
.walkme-survey-balloon .walkme-custom-balloon-mid-div {
  box-shadow: 0px 2px 6px 0px rgba(0, 0, 0, 0.5) !important;
}
.walkme-survey-balloon .walkme-custom-balloon-inner-div {
  background-color: #000000 !important;
  border: 1px solid #6f6f6f !important;
}
.walkme-survey-balloon .walkme-custom-balloon-top-div,
.walkme-survey-balloon .walkme-custom-balloon-bottom-div {
  background-color: transparent !important;
}
.walkme-survey-balloon .walkme-custom-side-border {
  display: none !important;
}
/* X */
.walkme-survey-balloon .walkme-custom-balloon-close-button {
  width: 48px !important;
  height: 48px !important;
  top: 0px !important;
  right: 0px !important;
  margin: 0px !important;
  padding: 0px !important;
  background-image: url(https://d2qhvajt3imc89.cloudfront.net/customers/IBM/Carbon_Templates/Shoutouts/IBM-Carbon_Shoutout-X.svg) !important;
  background-repeat: no-repeat !important;
  background-size: 10px !important;
  background-position: 19px 18px !important;
  font-size: 1px !important;
  color: transparent !important;
}
.walkme-survey-balloon .walkme-custom-balloon-close-button:hover {
  background-image: url(https://d2qhvajt3imc89.cloudfront.net/customers/IBM/Carbon_Templates/Balloons/IBM-Carbon_Balloon-X-Hover.svg) !important;
  background-size: 48px !important;
  background-position: 0px 0px !important;
}
.walkme-survey-balloon .walkme-custom-balloon-close-button:focus {
  background-image: url(https://d2qhvajt3imc89.cloudfront.net/customers/IBM/Carbon_Templates/Menu/IBM-Carbon_Menu-X-Focus.svg) !important;
  background-size: 48px !important;
  background-position: 0px 0px !important;
  outline: none !important;
}
/* Balloon Title */
.walkme-survey-balloon .walkme-custom-balloon-title {
  display: none !important;
}
/* Balloon Content */
.walkme-survey-balloon .walkme-custom-balloon-content {
  margin: 0px !important;
  padding: 16px 16px 48px !important;
}
/* Survey */
.walkme-survey-balloon .walkme-survey-title {
  margin: 0px 0px 48px !important;
  font-size: 32px !important;
  font-weight: 300 !important;
  line-height: normal !important;
  color: #ffffff !important;
}
.walkme-survey-balloon .walkme-survey-question-title {
  margin: 0px !important;
  padding: 0px 0px 8px !important;
  font-size: 20px !important;
  font-weight: 300 !important;
  line-height: normal !important;
  color: #ffffff !important;
}
.walkme-survey-balloon .walkme-survey-question-sub-title {
  margin: 0px !important;
  padding: 0px 0px 8px !important;
  font-size: 14px !important;
  font-weight: 300 !important;
  line-height: normal !important;
  color: #c6c6c6 !important;
}
.walkme-survey-balloon .walkme-survey-question-sub-title:empty {
  padding: 0px !important;
}
/* Radiobutton */
.walkme-survey-balloon .walkme-survey-answer-radiobutton-div {
  width: 18px !important;
  height: 18px !important;
  box-sizing: border-box !important;
  border: 1px solid #ffffff !important;
  border-radius: 10px !important;
}
.walkme-survey-balloon .walkme-survey-answer-radiobutton-div.selected {
  background-color: #ffffff !important;
  box-shadow: inset 0px 0px 0px 5px rgba(0, 0, 0, 1) !important;
}
.walkme-survey-balloon .walkme-survey-answer-radiobutton {
  display: none !important;
}
.walkme-survey-balloon .walkme-survey-radiobutton-answer .walkme-survey-answer-text {
  position: relative !important;
  top: -3px !important;
  padding: 0px 0px 0px 8px !important;
  font-size: 14px !important;
  font-weight: 300 !important;
  line-height: normal !important;
  color: #ffffff !important;
}
/* Checkbox */
.walkme-survey-balloon .walkme-survey-answer-label-checkbox {
  display: inline-block !important;
  width: 16px !important;
  height: 16px !important;
  box-sizing: border-box !important;
  border: 1px solid #ffffff !important;
  border-radius: 1px !important;
}
.walkme-survey-balloon .walkme-survey-answer-label-checkbox.walkme-survey-answer-label-checked {
  position: relative !important;
  background-color: #ffffff !important;
}
.walkme-survey-balloon .walkme-survey-answer-label-checkbox.walkme-survey-answer-label-checked:before {
  display: inline-block !important;
  width: 5px !important;
  height: 9px !important;
  position: absolute !important;
  top: 0px !important;
  left: 4px !important;
  transform: rotate(45deg) !important;
  border-bottom: 2px solid #161616 !important;
  border-right: 2px solid #161616 !important;
  content: '' !important;
}
.walkme-survey-balloon .walkme-survey-answer-checkbox {
  display: none !important;
}
.walkme-survey-balloon .walkme-survey-question-checkbox-answer .walkme-survey-answer-text {
  position: relative !important;
  top: -1px !important;
  padding: 0px 0px 0px 8px !important;
  font-size: 14px !important;
  font-weight: 300 !important;
  color: #ffffff !important;
}
/* NPS Survey */
.walkme-survey-balloon .walkme-nps-survey {
  margin-left: 0px !important;
}
.walkme-survey-balloon .walkme-survey-question-nps-answers {
  margin: 8px 0px 0px !important;
}
.walkme-survey-balloon .walkme-survey-nps-answer {
  position: relative !important;
  left: -1px !important;
  margin-left: 0px !important;
}
.walkme-survey-balloon .walkme-survey-answer-label-nps-radiobutton {
  border-color: #ffffff !important;
  font-size: 14px !important;
  font-weight: 300 !important;
  line-height: 30px !important;
  color: #ffffff !important;
}
.walkme-survey-balloon .walkme-survey-answer-label-nps-radiobutton:hover {
  background-color: #ffffff !important;
  border-color: #ffffff !important;
  color: #161616 !important;
}
.walkme-survey-balloon .selected > .walkme-survey-answer-label-nps-radiobutton {
  background-color: #c9deff !important;
  border-color: #c9deff !important;
  font-weight: 400 !important;
  color: #161616 !important;
}
.walkme-survey-balloon .walkme-survey-question-nps-scores-wrapper {
  margin: 8px 0px 0px !important;
}
.walkme-survey-balloon .walkme-survey-low-score-div,
.walkme-survey-balloon .walkme-survey-high-score-div {
  line-height: 15px !important;
}
.walkme-survey-balloon .walkme-survey-low-score-div span,
.walkme-survey-balloon .walkme-survey-high-score-div span {
  font-size: 12px !important;
  font-weight: 300 !important;
  line-height: normal !important;
  color: #c6c6c6 !important;
}
/* Text Fields */
.walkme-survey-balloon .walkme-survey-answer-textarea {
  padding: 12px 16px !important;
  background-color: #282828 !important;
  border-top: none !important;
  border-bottom: 1px solid #6f6f6f !important;
  border-right: none !important;
  border-left: none !important;
  font-size: 14px !important;
  font-weight: 300 !important;
  color: #c6c6c6 !important;
}
/* Balloon Footer */
.walkme-survey-balloon .walkme-custom-balloon-separator {
  display: none !important;
}
.walkme-survey-balloon .walkme-survey-question-count {
  margin: 16px 16px 16px !important;
  font-size: 12px !important;
  font-weight: 300 !important;
  line-height: normal !important;
  color: #c6c6c6 !important;
}
.walkme-survey-balloon .walkme-survey-question-count:empty {
  display: none !important;
}
.walkme-survey-balloon .walkme-survey-validation-errors {
  margin-top: 7px !important;
  font-size: 14px !important;
  font-weight: 300 !important;
  line-height: normal !important;
  color: #ffffff !important;
}
.walkme-survey-validation-errors:before {
  display: inline-block !important;
  width: 20px !important;
  height: 20px !important;
  position: relative !important;
  top: 5px !important;
  margin-right: 8px !important;
  background-image: url(https://d2qhvajt3imc89.cloudfront.net/customers/IBM/Carbon_Templates/Surveys/Survey_Error-Icon.svg) !important;
  background-repeat: no-repeat !important;
  background-size: 20px !important;
  background-position: center !important;
  content: '' !important;
}
.walkme-survey-balloon .walkme-survey-question-count + .walkme-survey-validation-errors {
  margin-top: 0px !important;
}
.walkme-survey-balloon .walkme-custom-balloon-buttons-wrapper {
  margin: 0px !important;
}
/* Buttons */
.walkme-survey-balloon .walkme-custom-balloon-button {
  width: auto !important;
  min-width: 160px !important;
  height: 48px !important;
  padding: 0px 64px 0px 16px !important;
  box-sizing: border-box !important;
  border-radius: 0px !important;
}
.walkme-survey-balloon .walkme-custom-balloon-normal-button {
  margin: 0px 16px 16px 16px !important;
  background-color: #A6C8FF !important;
  border: none !important;
}
.walkme-survey-balloon .walkme-custom-balloon-normal-button:hover {
  background-color: #7EB1FF !important;
}
.walkme-survey-balloon .walkme-custom-balloon-normal-button:focus {
  padding: 0px 62px 0px 14px !important;
  box-sizing: border-box !important;
  background-color: #A6C8FF !important;
  box-shadow: inset 0px 0px 0px 1px #000000 !important;
  border: 2px solid #ffffff !important;
  outline: none !important;
}
.walkme-survey-balloon .walkme-custom-balloon-weak-button {
  margin: 0px !important;
  background-color: transparent !important;
  border: 1px solid #ffffff !important;
}
.walkme-survey-balloon .walkme-custom-balloon-weak-button:hover {
  background-color: #ffffff !important;
}
.walkme-survey-balloon .walkme-custom-balloon-weak-button:focus {
  padding: 0px 62px 0px 14px !important;
  background-color: #ffffff !important;
  box-shadow: inset 0px 0px 0px 1px #000000 !important;
  border: 2px solid #ffffff !important;
  outline: none !important;
}
.walkme-survey-balloon .walkme-custom-balloon-button .walkme-custom-balloon-button-text {
  padding: 0px !important;
  text-align: left !important;
  font-size: 14px !important;
  line-height: normal !important;
}
.walkme-survey-balloon .walkme-custom-balloon-normal-button .walkme-custom-balloon-button-text {
  font-weight: 400 !important;
  color: #161616 !important;
}
.walkme-survey-balloon .walkme-custom-balloon-weak-button .walkme-custom-balloon-button-text {
  font-weight: 300 !important;
  color: #ffffff !important;
}
.walkme-survey-balloon .walkme-custom-balloon-weak-button:hover .walkme-custom-balloon-button-text {
  color: #161616 !important;
}
.walkme-survey-balloon .walkme-custom-balloon-weak-button:focus .walkme-custom-balloon-button-text {
  color: #161616 !important;
}
/* Firefox Fixes */
.walkme-survey-balloon.walkme-firefox .walkme-survey-answer-checkbox {
  display: inline-block !important;
  width: 16px !important;
  height: 16px !important;
  position: relative !important;
  top: -4px !important;
  left: 2px !important;
  opacity: 0 !important;
}
.walkme-survey-balloon.walkme-firefox .walkme-survey-question-checkbox-answer .walkme-survey-answer-text {
  padding-left: 10px !important;
  
}
.walkme-survey-balloon.walkme-firefox .walkme-survey-question-checkbox-answer .walkme-survey-answer-text:before {
  display: inline-block !important;
  width: 16px !important;
  height: 16px !important;
  position: absolute !important;
  top: 2px !important;
  left: -17px !important;
  box-sizing: border-box !important;
  border: 1px solid #ffffff !important;
  border-radius: 1px !important;
  content: '' !important;
  visibility: visible !important;
}
.walkme-survey-balloon.walkme-firefox input:checked + .walkme-survey-answer-text:before {
  background-color: #ffffff !important;
}
.walkme-survey-balloon.walkme-firefox input:checked + .walkme-survey-answer-text:after {
  display: inline-block !important;
  width: 5px !important;
  height: 10px !important;
  position: absolute !important;
  top: 4px !important;
  left: -11px !important;
  transform: rotate(45deg) !important;
  border-bottom: 2px solid #161616 !important;
  border-right: 2px solid #161616 !important;
  content: '' !important;
}
.walkme-survey-balloon.walkme-firefox .walkme-survey-nps-answer > input {
  visibility: hidden !important;
}
.walkme-direction-ltr.walkme-tab-header.walkme-override.walkme-css-reset{visibility: hidden;}
/* Custom Survey Styles UX.LG -- END */

#wm-shoutout-442346.wm-title*{
	  font-family: 'IBM Plex Sans',ibm-plex-sans,'Helvetica Neue',Arial,sans-serif !important;
}

.walkme-shoutout-442346 .wm-visual-design-rich-text p span,
.walkme-shoutout-442346 .wm-visual-design-rich-text span,
.walkme-shoutout-442346 .wm-visual-design-rich-text ul li span,
.walkme-shoutout-442346 wm-visual-design-button {
   font-family: 'IBM Plex Sans',ibm-plex-sans,'Helvetica Neue',Arial,sans-serif !important;
}

a {
  font-family: 'IBM Plex Sans',ibm-plex-sans,'Helvetica Neue',Arial,sans-serif !important;
}

.walkme-shoutout-442346 .wm-visual-design-button {
 font-family: 'IBM Plex Sans',ibm-plex-sans,'Helvetica Neue',Arial,sans-serif !important;
}
/* Shoutout Template, Picture Top UX.LG -- START */

.wm-design-template-326091.wm-outer-div {
  width: 640px !important;
  height: auto !important;
  padding: 0px !important;
  box-sizing: border-box !important;
  background-color: #000000 !important;
  box-shadow: 0px 2px 6px 0px rgba(0, 0, 0, 0.5) !important;
  border-radius: 0px !important;
}

.wm-design-template-326091.wm-outer-div * {
  font-family: 'IBM Plex Sans',ibm-plex-sans,'Helvetica Neue',Arial,sans-serif !important;
}

.wm-design-template-326091.wm-outer-div.wm-position-center {
  position: fixed !important;
  top: 50% !important;
  left: 50% !important;
  transform: translate(-50%,-50%) !important;
}

.wm-design-template-326091 .wm-close-button {
  width: 48px !important;
  height: 48px !important;
  top: 0px !important;
  right: 0px !important;
  background-image: url(https://d2qhvajt3imc89.cloudfront.net/customers/IBM/Carbon_Templates/Shoutouts/IBM-Carbon_Shoutout-X.svg) !important;
  background-repeat: no-repeat !important;
  background-size: 10px !important;
  background-position: 19px 18px !important;
  font-size: 1px !important;
  color: transparent !important;
}

.wm-design-template-326091 .wm-close-button:hover {
  background-image: url(https://d2qhvajt3imc89.cloudfront.net/customers/IBM/Carbon_Templates/Balloons/IBM-Carbon_Balloon-X-Hover.svg) !important;
  background-size: 48px !important;
  background-position: 0px 0px !important;
}

.wm-design-template-326091 .wm-close-button:active {
  background-position: 0px 0px !important;
}

.wm-design-template-326091 .wm-close-button:focus {
  background-image: url(https://d2qhvajt3imc89.cloudfront.net/customers/IBM/Carbon_Templates/Menu/IBM-Carbon_Menu-X-Focus.svg) !important;
  background-size: 48px !important;
  background-position: 0px 0px !important;
  outline: none !important;
}

.wm-design-template-326091 .wm-title {
  height: auto !important;
  margin: 0px !important;
  padding: 0px !important;
}

.wm-design-template-326091 .wm-title img {
  width: 100% !important;
  height: auto !important;
  margin: 0px !important;
  padding: 0px !important;
  text-align: center !important;
}

.wm-design-template-326091 .wm-template-text {
  margin: -8px 0px 0px !important;
  padding: 16px 72px 48px 16px !important;
  text-align: left !important;
  font-size: 14px !important;
  font-weight: 400 !important;
  line-height: 20px !important;
  color: #ffffff !important;
}

.wm-design-template-326091 .wm-template-text b,
.wm-design-template-326091 .wm-template-text * b {
  font-weight: 700 !important;
}

.wm-design-template-326091 .wm-template-text a,
.wm-design-template-326091 .wm-template-text * a {
  text-decoration: underline !important;
  color: #78a9ff !important;
}

.wm-design-template-326091 .wm-template-text a:hover,
.wm-design-template-326091 .wm-template-text * a:hover {
  text-decoration: underline !important;
  color: #a6c8ff !important;
}

.wm-design-template-326091 .wm-template-text a:focus,
.wm-design-template-326091 .wm-template-text * a:focus {
  box-sizing: border-box !important;
  box-shadow: inset 0px -2px #78a9ff !important;
  text-decoration: none !important;
  color: #78a9ff !important;
}

.wm-design-template-326091 .wm-template-text a.walkme-accessible-focus {
  outline: none !important;
}

.wm-design-template-326091 .wm-template-text .wm-main-title {
  padding: 0px 0px 16px !important;
  text-align: left !important;
  font-size: 28px !important;
  font-weight: 400 !important;
  line-height: 36px !important;
  color: #ffffff !important;
}

.wm-design-template-326091 .buttons-wrapper {
  text-align: right !important;
}

.wm-design-template-326091 .wm-blue-btn {
  display: inline-block !important;
  width: auto !important;
  min-width: 224px !important;
  height: 48px !important;
  float: right !important;
  margin: 0px 16px 16px !important;
  padding: 0px 64px 0px 16px !important;
  box-sizing: border-box !important;
  background-color: #d0e2ff !important;
  box-shadow: none !important;
  border: 2px solid #d0e2ff !important;
  border-radius: 0px !important;
  text-align: left !important;
  font-size: 14px !important;
  font-weight: 400 !important;
  line-height: 44px !important;
  color: #161616 !important;
}

.wm-design-template-326091 .wm-blue-btn:hover {
  background-color: #ABCCFF !important;
  border: 2px solid #ABCCFF !important;
}

.wm-design-template-326091 .wm-blue-btn:focus {
  background-color: #d0e2ff !important;
  box-sizing: border-box !important;
  background-color: #d0e2ff !important;
  box-shadow: inset 0px 0px 0px 1px #000000 !important;
  border: 2px solid #085DFF !important;
  outline: none !important;
  line-height: 44px !important;
}

.wm-design-template-326091 .wm-close-link {
  display: inline-block !important;
  width<!DOCTYPE html>
<!-- saved from url=(0159)https://au-syd.dai.cloud.ibm.com/analytics/notebooks/v2/700c1023-d415-4a39-8aed-b3d03cb34c08/view?projectid=d926fe84-3ac4-4be5-bb02-38aafe0cd04c&context=cpdaas -->
<html class="html" lang="en"><head><meta http-equiv="Content-Type" content="text/html; charset=UTF-8"><title>price — shyam | IBM watsonx.ai Studio</title><meta http-equiv="X-UA-Compatible" content="IE=edge"><meta name="viewport" content="initial-scale=1.0, maximum-scale=1.0, user-scalable=0"><link rel="icon" type="image/svg+xml" sizes="any" href="https://au-syd.dai.cloud.ibm.com/graphics/favicon-32x32.svg?v=3.0.2"><link rel="stylesheet" href="./price — shyam _ IBM watsonx.ai Studio_files/nav-carbon10.aee29bc70576f28d647b.min.css"><link data-chunk="commonNav" rel="preload" as="script" href="./price — shyam _ IBM watsonx.ai Studio_files/nav.292457c12ab5afd9b996.min.js.download"><script type="text/javascript" async="true" src="./price — shyam _ IBM watsonx.ai Studio_files/walkme_e5295567d48743d68ad93f178214a8ea_https.js.download" crossorigin="" integrity=""></script><script type="text/javascript" src="./price — shyam _ IBM watsonx.ai Studio_files/commons.59560acdd69ed701c941.js.gz" async="" status="loaded"></script><script type="text/javascript" src="./price — shyam _ IBM watsonx.ai Studio_files/walkme.dynamic.js.gz" async="" status="loaded"></script><script type="text/javascript" src="./price — shyam _ IBM watsonx.ai Studio_files/controller.js.download" async="" defer=""></script><script type="text/javascript" async="" src="./price — shyam _ IBM watsonx.ai Studio_files/analytics.min.js.download"></script><script type="text/javascript" src="./price — shyam _ IBM 

<%-- 
    Document   : addBranch
    Created on : Mar 11, 2019, 4:06:10 PM
    Author     :salinda
--%>

<%@page contentType="text/html" pageEncoding="UTF-8"%>
<%@ taglib prefix="c" uri="http://java.sun.com/jsp/jstl/core" %>
<%@ taglib prefix="fmt" uri="http://java.sun.com/jsp/jstl/fmt" %> 
<%@ taglib prefix="sql" uri="http://java.sun.com/jsp/jstl/sql"%>
<!DOCTYPE html>

<html>
    <head>
        <jsp:include page="/WEB-INF/jsp.partial/_HeaderPartial.jsp"/>

    </head>
    <body class="hold-transition skin-blue sidebar-mini">
        <sql:setDataSource var = "dataSource" driver="com.mysql.jdbc.Driver"
                           url = "${_ts_qms_db_url}"
                           user = "${_ts_qms_db_un}"  password = "${_ts_qms_db_pw}"/>


        <sql:query dataSource="${dataSource}" var="results" scope="request">
            SELECT *
            from branch where Level= 0
        </sql:query> 
        <sql:query dataSource="${dataSource}" var="region" scope="request">
            SELECT BranchId,Branch
            from branch 
        </sql:query>

        <sql:query dataSource="${dataSource}" var="global" scope="request">
            SELECT BranchId,Branch
            from branch where Level = -1;
        </sql:query>
        <sql:query dataSource="${dataSource}" var="local" scope="request">
            SELECT BranchId,Branch
            from branch where Level = -3;
        </sql:query>
        <sql:query dataSource="${dataSource}" var="area" scope="request">
            SELECT BranchId,Branch
            from branch where Level = -4;
        </sql:query>
        <a  href="?branchId=10" id="btnBranch" class="hide" />
        <div class="wrapper">
            <header class="main-header">
                <!-- Logo -->

                <jsp:include page="/WEB-INF/jsp.partial/_LogoParial.jsp"/>
                <!-- Header Navbar: style can be found in header.less -->
                <nav class="navbar navbar-static-top">

                    <a href="#" class="sidebar-toggle" data-toggle="push-menu" role="button">
                        <span class="sr-only">Toggle navigation</span>
                    </a>
                    </a>
                    <div class="navbar-custom-menu">
                        <ul class="nav navbar-nav">
                            <!-- Messages: style can be found in dropdown.less-->
                            <li class="dropdown messages-menu">
                                <!-- search form -->
                                <form action="#" method="get" class="sidebar-form">
                                    <div class="input-group">
                                        <input type="text" name="q" class="form-control" placeholder="Search...">
                                        <span class="input-group-btn">
                                            <button type="submit" name="search" id="search-btn" class="btn btn-flat">
                                                <i class="fa fa-search"></i>
                                            </button>
                                        </span>
                                    </div>
                                </form>
                                <!-- /.search form -->

                            </li>

                            <!-- Control Sidebar Toggle Button -->
                            <jsp:include page="/WEB-INF/jsp.partial/_LogedInUser.jsp"/>
                        </ul>
                    </div>
                </nav>
            </header>
            <!-- Left side column. contains the logo and sidebar -->


            <jsp:include page="/WEB-INF/jsp.partial/_MenuPartial.jsp"/>
            <!-- Content Wrapper. Contains page content -->
            <div class="content-wrapper create-group">
                <!-- Content Header (Page header) -->
                <section class="content-header">               
                    <section class="content-header">
                        <ol class="breadcrumb">
                            <!--                            <li><b>Select Branch</b></li>-->
                            <li>
                                <!--                                <select class="form-control" name="branchChoser" id="branchChoser" >
                                
                                <c:forEach  items="${region.rows}" var="row">
                                    <option value="<c:out value="${row.BranchId}"/>">
                                    <c:out value="${row.Branch}"/>
                                </option>
                                </c:forEach>
                            </select>-->
                            </li>
                        </ol>

                        <!--                    <button type="button" class="btn btn-primary" onclick="loadData()">filter</button>  -->
                    </section>
                </section>

                <!-- Main content -->
                <section class="content">
                    <div class="row">

                        <button type="button" class="btn btn-primary" data-toggle="modal" data-target="#myModal">Add New Branch</button>

                        <div class="table-responsive">
                            <table class="table  table-striped table-bordered">
                                <thead>
                                    <tr>
                                        <th>ID</th>
                                        <th>Branch Name</th>
                                        <th>Branch Code</th>
<!--                                        <th>Local region</th>-->
                                        <th>Area</th>
                                        <th>Seating Capacity</th> 
                                        <th>Status</th>
                                        <th>Action</th>
                                    </tr>
                                </thead>
                                <tbody>
                                    <c:forEach items="${results.rows}" var="row" >
                                        <%--<c:if test="${row.branchId==param.branchId}">--%>
                                        
                                        <tr>
                                            <td> <c:out value = "${row.branchId}"/></td>
                                            <td> <c:out value = "${row.branch}"/></td>
                                            <td> <c:out value = "${row.branchCode}"/></td>
<!--                                            <td> <c:out value = "${row.branch}"/></td>-->
                                            <sql:query dataSource="${dataSource}" var="parentBranch" scope="request">
                                                SELECT *
                                                from branch where branchId=${row.ParentBranch}
                                            </sql:query> 
                                            <c:forEach items="${parentBranch.rows}" var="parent" >
                                                 <td> <c:out value = "${parent.branch}"/></td>
                                            </c:forEach>
                                            
                                            <td> <c:out value = "${row.seatingCapacity}"/></td>
                                            <td>  <c:if test="${row.isAct==1}">
                                                    Active
                                                </c:if>  
                                                <c:if test="${row.isAct==0 || row.isAct==null }">
                                                    Inactive
                                                </c:if></td>


                                            <td>
                                                <ul>




                                                    <li><a href="#"  data-toggle="modal" data-target="#myModal1" onclick="editBranch('${row.branchId}', '${row.branch}', '${row.branchCode}',
                                                                    '${row.address}', '${row.email1}', '${row.branchIp}',
                                                                    '${row.syncPort}', '${row.seatingCapacity}',${row.isAct})" ><i class="fa fa-pencil" aria-hidden="true" title="Edit"></i></a></li>

                                                    <li>
                                                        <c:if test="${row.isAct==0 || row.isAct==null}">


                                                            <a href="#" id="btnAct${row.branchId}"  onclick="changeAct('${row.branchId}', '${row.isAct}')" >
                                                                <i class="fa fa-check" aria-hidden="true" title="Active"></i> 
                                                            </a> 
                                                        </c:if>  
                                                        <c:if test="${row.isAct==1}">
                                                            <!--                                                  class="hide"-->
                                                            <a id="btnDeact${row.isAct}" href="#"  onclick="changeDiac('${row.branchId}')" >
                                                                <i class=" fa fa-low-vision"  style="color:greenyellow;  " aria-hidden="true" title="InActive"></i>  
                                                            </a>
                                                        </c:if>  


                                                    </li>

                                                </ul>


                                            </td>          
                                        </tr>
                                        <%--</c:if>--%>
                                    </c:forEach>

                                </tbody>
                            </table>
                        </div>

                    </div>
            </div>
        </section>
        <!-- /.content -->
    </div>
    <!-- ./wrapper -->
    <!-- Add new -->
    <div class="modal fade" id="myModal" tabindex="-1" role="dialog" aria-labelledby="myModalLabel">
        <div class="modal-dialog" role="document">
            <div class="modal-content">
                <div class="modal-header">
                    <button type="button" class="close" data-dismiss="modal" aria-label="Close"><span aria-hidden="true">&times;</span></button>
                    <h4 class="modal-title" id="myModalLabel">New Branch</h4>
                </div>
                <div class="modal-body">
                    <form class="form-horizontal">
                        <div class="form-group">
                            <label class="col-sm-3 control-label">Branch Name</label>
                            <div class="col-sm-9">
                                <input type="Text" id="branchName" class="form-control" placeholder="Branch Name">
                            </div>
                        </div>
                        <div class="form-group">
                            <label class="col-sm-3 control-label">Branch Code</label>
                            <div class="col-sm-9">
                                <input type="Text" id="branchCode" class="form-control" placeholder="Branch Code">
                            </div>
                        </div>
                        <div class="form-group">
                            <label class="col-sm-3 control-label">Global Region</label>
                            <div class="col-sm-9">
                                <div id="branchGlobalRegionDiv">


                                    <select class="form-control" name="Global" >

                                        <c:forEach  items="${global.rows}" var="row">
                                            <option value="<c:out value="${row.BranchId}"/>">
                                                <c:out value="${row.Branch}"/>
                                            </option>
                                        </c:forEach>
                                    </select>

                                </div>
                            </div>
                        </div>
                        <div class="form-group">
                            <label class="col-sm-3 control-label">Country</label>
                            <div class="col-sm-9">
                                <!--  <select class="form-control" name="branchAreaDiv"  >
                                <c:forEach  items="${global.rows}" var="row">
                                    <option value="<c:out value="${row.BranchId}"/>">
                                    <c:out value="${row.Branch}"/>
                                </option>
                                </c:forEach>
                            </select>-->
                                <input type="Text" id="branchCountryDiv" class="form-control" placeholder="Country" >
                            </div>
                        </div>
                        <div class="form-group">
                            <label class="col-sm-3 control-label">Local region</label>
                            <div class="col-sm-9">
                                <div id="branchLocalRegionDiv">
                                    <select class="form-control" name="branchLocalRegionDiv"  >

                                        <c:forEach  items="${local.rows}" var="row">
                                            <option value="<c:out value="${row.BranchId}"/>">
                                                <c:out value="${row.Branch}"/>
                                            </option>
                                        </c:forEach>
                                    </select>
                                </div>
                            </div>
                        </div>
                        <div class="form-group">
                            <label class="col-sm-3 control-label">Area</label>
                            <div class="col-sm-9">
                                <div id="branchAreaDivddd">
                                    <select class="form-control" name="branchAreaDiv" id="branchAreaDiv" >

                                        <c:forEach  items="${area.rows}" var="row">
                                            <option value="<c:out value="${row.BranchId}"/>">
                                                <c:out value="${row.Branch}"/>
                                            </option>
                                        </c:forEach>
                                    </select>
                                </div>
                            </div>
                        </div>
                        <div class="form-group">
                            <label class="col-sm-3 control-label">Branch Address</label>
                            <div class="col-sm-9">
                                <input type="text" id="branchAddress" class="form-control" placeholder="Branch Address">
                            </div>
                        </div>
                        <div class="form-group">
                            <label class="col-sm-3 control-label">Branch IP</label>
                            <div class="col-sm-9">
                                <input type="text" id="branchIP" class="form-control" placeholder="192.168.1.96">
                            </div>
                        </div>
                        <div class="form-group">
                            <label class="col-sm-3 control-label">Sync Port</label>
                            <div class="col-sm-9">
                                <input type="text" id="syncPort" class="form-control" placeholder="8080">
                            </div>
                        </div>
                        <div class="form-group">
                            <label class="col-sm-3 control-label">Contact Number</label>
                            <div class="col-sm-9">
                                <input type="text" id="branchContactNumber" class="form-control" placeholder="+94777355075">
                            </div>
                        </div>
                        <div class="form-group">
                            <label class="col-sm-3 control-label">Email Address</label>
                            <div class="col-sm-9">
                                <input type="text" id="branchEmail" class="form-control" placeholder="Email Address">
                            </div>
                        </div>
                        <!--                        <div class="form-group">
                                                    <label class="col-sm-3 control-label">GPS Location </label>
                                                    <div class="col-sm-9">
                                                        <span>Long</span>
                                                        <input style="width:45%;margin-top: 5px;" type="text" id="branchLocationLong" class="form-control" placeholder="GPS Location">
                                                        <span>Lat..</span>
                                                        <input style="width:45%; margin-top: 5px;" type="text" id="branchLocationLat" class="form-control" placeholder="GPS Location">
                        
                                                    </div>
                                                    <button style="margin-left:20px;border: 0;background: transparent;">
                                                        <a href="https://goo.gl/maps/Zme5MYXEyZv" type="button" class="btn btn-primary" target="_blank">Map</a>
                                                    </button>
                        
                                                </div>-->
                        <div class="form-group">
                            <label class="col-sm-3 control-label">Seating Capacity</label>
                            <div class="col-sm-9">
                                <input type="number" id="seatingCapacity" class="form-control" placeholder="95">
                            </div>
                        </div>
                        <div class="form-group">
                            <label class="col-sm-3 control-label">Active</label>
                            <div class="col-sm-9">
                                <div class="checkbox">
                                    <label>
                                        <input type="checkbox" id="BranchIsActive">
                                    </label>
                                </div>
                            </div>
                        </div>

                    </form>
                </div>
                <jsp:include page="/WEB-INF/jsp.partial/_PartialErrorSuccess.jsp"/>

                <div class="modal-footer">
                    <button type="button" onclick="addBranch()" class="btn btn-primary" >Save</button>
                    <button type="button" id="branchSaveCancelBtn" class="btn btn-default" data-dismiss="modal">Cancel</button>
                </div>
            </div>
        </div>
    </div>



    <!-- edit -->
    <div class="modal fade" id="myModal1" tabindex="-1" role="dialog" aria-labelledby="myModalLabel">
        <div class="modal-dialog" role="document">
            <div class="modal-content">
                <div class="modal-header">
                    <button type="button" class="close" data-dismiss="modal" aria-label="Close"><span aria-hidden="true">&times;</span></button>
                    <h4 class="modal-title" id="myModalLabel">Edit Branch</h4>
                </div>
                <div class="modal-body">
                    <form class="form-horizontal">
                        <div class="form-group">
                            <label class="col-sm-3 control-label">Branch Name</label>
                            <div class="col-sm-9">
                                <input type="Text" id="branchNameEdit" class="form-control" placeholder="Indore M.P.">
                                <input type="hidden" id="BranchIdEdit" class="form-control" placeholder="" >
                            </div>
                        </div>
                        <div class="form-group">
                            <label class="col-sm-3 control-label">Branch Code</label>
                            <div class="col-sm-9">
                                <input type="Text" id="branchCodeEdit" class="form-control" placeholder="4433">
                            </div>
                        </div>
                        <div class="form-group">
                            <label class="col-sm-3 control-label">Global Region</label>
                            <div class="col-sm-9">
                                <div >
                                    <select class="form-control" name="globalRegionDropDownDiv" id="globalRegionDropDownDivEdit" >
                                        <c:forEach  items="${global.rows}" var="row">
                                            <option value="<c:out value="${row.BranchId}"/>">
                                                <c:out value="${row.Branch}"/>
                                            </option>

                                        </c:forEach> 
                                    </select>
                                </div>
                            </div>
                        </div>
                        <div class="form-group">
                            <label class="col-sm-3 control-label">Country</label>
                            <div class="col-sm-9">
                                <div >
                                    <input type="Text" id="branchCountryDivEdit" class="form-control" placeholder="Country" >
                                    <!--                                    <select class="form-control" name="globalRegionDropDownDiv" id="branchCountryDivEdit" >
                                    <c:forEach  items="${global.rows}" var="row">
                                        <option value="<c:out value="${row.BranchId}"/>">
                                        <c:out value="${row.Branch}"/>
                                    </option>
                                    </c:forEach>
                                </select>-->
                                </div>
                            </div>
                        </div>
                        <div class="form-group">
                            <label class="col-sm-3 control-label">Local region</label>
                            <div class="col-sm-9">
                                <div >
                                    <select class="form-control" name="globalRegionDropDownDiv" id="branchLocalRegionDivEdit" >
                                        <c:forEach  items="${local.rows}" var="row">
                                            <option value="<c:out value="${row.BranchId}"/>">
                                                <c:out value="${row.Branch}"/>
                                            </option>
                                        </c:forEach>
                                    </select>
                                </div>
                            </div>
                        </div>
                        <div class="form-group">
                            <label class="col-sm-3 control-label">Area</label>
                            <div class="col-sm-9">
                                <div >
                                    <select class="form-control" name="globalRegionDropDownDiv" id="branchAreaDivEdit" >
                                        <c:forEach  items="${area.rows}" var="row">
                                            <option value="<c:out value="${row.BranchId}"/>">
                                                <c:out value="${row.Branch}"/>
                                            </option>
                                        </c:forEach>
                                    </select>
                                </div>
                            </div>
                        </div>
                        <div class="form-group">
                            <label class="col-sm-3 control-label">Branch Address</label>
                            <div class="col-sm-9">
                                <input type="text" id="branchAddressEdit" class="form-control" placeholder="Main Road Colombo">
                            </div>
                        </div>
                        <div class="form-group">
                            <label class="col-sm-3 control-label">Branch IP</label>
                            <div class="col-sm-9">
                                <input type="text" id="branchIPEdit" class="form-control" placeholder="192.168.1.51">
                            </div>
                        </div>
                        <div class="form-group">
                            <label class="col-sm-3 control-label">Sync Port</label>
                            <div class="col-sm-9">
                                <input type="text" id="syncPortEdit" class="form-control" placeholder="8080">
                            </div>
                        </div>
                        <div class="form-group">
                            <label class="col-sm-3 control-label">Email Address</label>
                            <div class="col-sm-9">
                                <input type="text" id="branchEmailEdit" class="form-control" placeholder="example@gmail.com">
                            </div>
                        </div>
                        <div class="form-group">
                            <label class="col-sm-3 control-label">Contact Number</label>
                            <div class="col-sm-9">
                                <input type="text" id="branchContactNumberEdit" class="form-control" placeholder="+912233443322">
                            </div>
                        </div>
                        <!--                        <div class="form-group">
                                                    <label class="col-sm-3 control-label">GPS Location </label>
                                                    <div class="col-sm-9">
                                                        <span>Long</span>
                                                        <input style="width:50%;margin-top: 6px;" type="text" class="form-control" placeholder="GPS Location">
                                                        <span>Lat..</span>
                                                        <input style="width:50%; margin-top: 6px;" type="text" class="form-control" placeholder="GPS Location">
                        
                                                    </div>
                                                    <button style="margin-left:20px;border: 0;
                                                            background: transparent;">
                                                        <a href="https://goo.gl/maps/Zme5MYXEyZv" type="button" class="btn btn-primary" target="_blank">Map</a>
                                                    </button>
                        
                                                </div>-->

                        <div class="form-group">
                            <label class="col-sm-3 control-label">Seating Capacity</label>
                            <div class="col-sm-9">
                                <input type="number" id="seatingCapacityEdit" class="form-control" placeholder="95">
                            </div>
                        </div>
                        <div class="form-group">
                            <label class="col-sm-3 control-label">Active</label>
                            <div class="col-sm-9">
                                <div class="checkbox">
                                    <label>
                                        <input type="checkbox" id="BranchIsActiveEdit">
                                    </label>
                                </div>
                            </div>
                        </div>
                    </form>
                    <jsp:include page="/WEB-INF/jsp.partial/_PartialErrorSuccess.jsp"/>
                </div>
                <div class="modal-footer">
                    <button type="button" onclick="updateBranch()" class="btn btn-primary">Save</button>
                    <button type="button" class="btn btn-default branchSaveCancelBtn" data-dismiss="modal">Cancel</button>
                </div>
            </div>
        </div>
    </div>
    <jsp:include page="/WEB-INF/jsp.partial/_ScriptPartial.jsp"/>

    <script>
        ﻿$(document).ready(function () {

            $(".BranchMangmtMenu").addClass("active");
            $(".addBranchMenu").addClass("active");

        });

        $(document).ready(function () {

            $('.dataTables_filter input').addClass('searchinput');

            $(".searchinput").keyup(function () {
                $(this).next().toggle(Boolean($(this).val()));
            });
            $(".searchclear").toggle(Boolean($(".searchinput").val()));
            $(".searchclear").click(function () {
                $(this).prev().val('').focus();
                $(this).hide();
                var table = $('.table').DataTable();
                //clear datatable
                table
                        .search('')
                        .columns().search('')
                        .draw();
            });

        });
    </script>
    <script>
        $(document).on('click', '.browse', function () {
            var file = $(this).parent().parent().parent().find('.file');
            file.trigger('click');
        });
        $(document).on('change', '.file', function () {
            $(this).parent().find('.form-control').val($(this).val().replace(/C:\\fakepath\\/i, ''));
        });
    </script>
</body>
</html>

<!--<script src="~/Scripts/TSBYS/Branch/branch.js"></script>-->


<script>

    $(document).ready(function () {
        $('.table').DataTable();
    });

</script>
<script>
    function clearFields() {
        $('.SuccessMsge').empty();
        $('.ErrorMsge').empty();
        var branchName = $('#branchName').val('');
        var branchCode = $('#branchCode').val('');
        var branchGlobalRegion = $('#branchGlobalRegion').val('');
        var branchCountry = $('#branchCountry').val('');
        var branchLocalRegion = $('#branchLocalRegion').val('');
        var branchArea = $('#branchArea').val('');
        var branchAddress = $('#branchAddress').val('');
        var branchContactNumber = $('#branchContactNumber').val('');
        var branchEmail = $('#branchEmail').val();
        var branchLocationLong = $('#branchLocationLong').val('');
        var branchLocationLat = $('#branchLocationLat').val();
        var branchAvgWaitingTime = $('#branchAvgWaitingTime').val('');
        var branchAvgServingTime = $('#branchAvgServingTime').val('');
        var branchIP = $('#branchIP').val('');
        var syncPort = $('#syncPort').val('');
        var seatingCapacity = $('#seatingCapacity').val('');
    }
    function addBranch() {


        var data = {};
        var userIsActive = 0;
        var branchId = $('#branchChoser').val();


        var branchName = $('#branchName').val();
        var branchCode = $('#branchCode').val();
        var branchGlobalRegion = $('#branchGlobalRegion').val();
        var branchCountry = $('#branchCountry').val();
        var branchLocalRegion = $('#branchLocalRegion').val();
        var branchArea = $('#branchAreaDiv').val();
        var branchAddress = $('#branchAddress').val();
        var branchContactNumber = $('#branchContactNumber').val();
        var branchEmail = $('#branchEmail').val();
        var branchLocationLong = $('#branchLocationLong').val();
        var branchLocationLat = $('#branchLocationLat').val();
        var branchAvgWaitingTime = $('#branchAvgWaitingTime').val();
        var branchAvgServingTime = $('#branchAvgServingTime').val();
        var branchIP = $('#branchIP').val();
        var syncPort = $('#syncPort').val();
        var seatingCapacity = $('#seatingCapacity').val();
        if (seatingCapacity == null || seatingCapacity == "") {
            seatingCapacity = 0;
        }
        var BranchIsActive = 0;
        if ($('#BranchIsActive').is(":checked")) {
            BranchIsActive = 1;
        }

        var isValid = true;
        var Msge = "<ul>";

        if (branchName == null || branchName == "") {
            isValid = false;
            Msge += "<li>Branch Name is empty!</li>";
        }
        if (branchCode == null || branchCode == "") {
            isValid = false;
            Msge += "<li>Branch Code is empty!</li>";
        }
        if (branchIP == null || branchIP == "") {
            isValid = false;
            Msge += "<li>Branch ip is empty!</li>";
        }

        Msge += "</ul>";

        if (isValid) {

            var data = {};
            data["branch"] = branchName;
            data["branchCode"] = branchCode;
            //data[ "branchGlobalRegion"] = branchGlobalRegion;
            //data["branchCountry"] = branchCountry;
            //data["branchLocalRegion"] = branchLocalRegion;
            data["parentBranch"] = branchArea;
            data["address"] = branchAddress;
            //  data["Telephone1"] = branchContactNumber;
            data["email1"] = branchEmail;
            //  data["branchLocationLong"] = branchLocationLong;
            //  data["branchLocationLat"] = branchLocationLat;
            data["avgWaitingTime"] = branchAvgWaitingTime;
            data["avgServingTime"] = branchAvgServingTime;
            data["isAct"] = BranchIsActive;
            data["level"] = 0;
            data["branchIp"] = branchIP;
            data["syncPort"] = syncPort;
            data["seatingCapacity"] = seatingCapacity;
            alert(branchArea);
            var submitData = $.ajax({
                url: "addBranch",
                contentType: "application/json",
                data: JSON.stringify(data),
                dataType: 'json',
                timeout: 20000,
                type: 'POST'


            });
            submitData.done(function (json) {
                // pageReload();
                var message = "Added successfuly";
                if (json.message === "success") {

                    //swal('Alert!', message, 'success')
                    swal({title: 'Alert!', text: message, type: "success"},
                            function () {
                                location.reload();
                            }
                    );
                    //   $('#myModal1').modal().hide();
                    //  location.reload(); 

                } else if (json.message === "FAIL") {

                    swal('Alert!', "Try again", 'error');
                } else if (json.message === "Main Display already Exist") {
                    swal('Alert!', "Main Display already Exist", 'error');
                }

            });
            // $('#UserEditCancleBtn').click();
        }  //}
        // 
        //userActiveTeller

        else {
            ShowErrorMsge(Msge);
        }
    }
    function ShowErrorMsge(Msge) {
        $('.SuccessMsge').empty();
        $('.ErrorMsge').empty().append(Msge);
    }
    function ShowSuccessMsge(Msge) {
        $('.ErrorMsge').empty();
        $('.SuccessMsge').empty().append(Msge);
    }

    function clearMsges() {
        $('.SuccessMsge').empty();
        $('.ErrorMsge').empty();
    }

</script>
<script>
    function changeAct(id, isAct) {
        //        alert(isAct);
        if (isAct === '1') {
            document.getElementById("btnDeact" + id).classList.remove("hide");
            document.getElementById("btnAct" + id).classList.add("hide");
            changeDiac(id);
        } else {
            document.getElementById("btnAct" + id).classList.remove("hide");
            document.getElementById("btnDeact" + id).classList.add("hide");
            changeAct(id);
        }


    }
    function changeDiac(id) {
        //        alert("changeDiac " + id);
        var data = {};
        var branchId = id;
        data["branchId"] = branchId;
        data["isAct"] = 0;
        var submitData = $.ajax({
            url: "branchActive",
            contentType: "application/json",
            data: JSON.stringify(data),
            dataType: 'json',
            timeout: 20000,
            type: 'POST'


        });
        submitData.done(function (json) {

            //            var responseServer = $.parseJSON(json);
            //            var status = responseServer.STATUS;
            var message = "Status changed Successfuly";
            //alert(json.message);
            if (json.message === "status changed!") {
                //pageReload();
                swal({title: 'Alert!', text: message, type: "success"},
                        function () {
                            location.reload();
                        }
                );
            } else if (json.message === "fail") {
                //  alert("Alerts eror");
                swal('Alert!', "Try again", 'error');
            }

        });
    }
    function changeAct(id) {

        var data = {};
        var branchId = id;
        data["branchId"] = branchId;
        data["isAct"] = 1;
        var submitData = $.ajax({
            url: "branchActive",
            contentType: "application/json",
            data: JSON.stringify(data),
            dataType: 'json',
            timeout: 20000,
            type: 'POST'


        });
        submitData.done(function (json) {


            //            var responseServer = $.parseJSON(json);
            //            var status = responseServer.STATUS;
            var message = "Status changed Successfuly";
            if (json.message === "status changed!") {
                //pageReload();
                swal({title: 'Alert!', text: message, type: "success"},
                        function () {
                            location.reload();
                        }
                );
            } else if (json.message === "fail") {
                // alert("Alerts eror");
                swal('Alert!', "Try again", 'error');
            }

        });
    }
    function pageReload() {
        setTimeout(function () {
            window.location.reload(1);
        }, 8000);
    }


</script>
<script>
    function editBranch(branchId, branch, branchCode, branchAddress, email1, BranchIP, SyncPort, seatingCapacity, status) {



        $('.SuccessMsge').empty();
        $('.ErrorMsge').empty();
        $('#BranchIdEdit').val(branchId);
        $('#branchNameEdit').val(branch);
        $('#branchCodeEdit').val(branchCode);
//            $('#branchGlobalRegionEdit').val(branchGlobalRegion);
//            $('#branchCountryEdit').val(branchCountry);
//            $('#branchLocalRegionEdit').val(branchLocalRegion);
//            $('#branchAreaEdit').val(branchArea);
        $('#branchAddressEdit').val(branchAddress);
        //      $('#branchContactNumberEdit').val(Telephone1);
        $('#branchEmailEdit').val(email1);
        //$('#branchLocationLongEdit').val(data.branchCode);
        // $('#branchLocationLatEdit').val(data.branchCode);
        //$//('#branchAvgWaitingTimeEdit').val(data.branchCode);
        //$('#branchAvgServingTimeEdit').val(data.branchCode);
        $('#branchIPEdit').val(BranchIP);
        $('#syncPortEdit').val(SyncPort);
        $('#seatingCapacityEdit').val(seatingCapacity);
        if (status == 1) {
            document.getElementById("BranchIsActiveEdit").checked = true;
        } else {
            document.getElementById("BranchIsActiveEdit").checked = false;
        }
    }
    function updateBranch() {

        var branchId = $('#BranchIdEdit').val();
        var branchName = $('#branchNameEdit').val();
        var branchCode = $('#branchCodeEdit').val();
        var branchGlobalRegion = $('#branchGlobalRegionEdit').val();
        var branchCountry = $('#branchCountryEdit').val();
        var branchLocalRegion = $('#branchLocalRegionEdit').val();
        var branchArea = $('#branchAreaEdit').val();
        var branchAddress = $('#branchAddressEdit').val();
        var branchContactNumber = $('#branchContactNumberEdit').val();
        var branchEmail = $('#branchEmailEdit').val();
        var branchLocationLong = $('#branchLocationLongEdit').val();
        var branchLocationLat = $('#branchLocationLatEdit').val();
        var branchAvgWaitingTime = $('#branchAvgWaitingTimeEdit').val();
        var branchAvgServingTime = $('#branchAvgServingTimeEdit').val();
        var branchIP = $('#branchIPEdit').val();
        var syncPort = $('#syncPortEdit').val();
        var seatingCapacity = $('#seatingCapacityEdit').val();
        if (seatingCapacity == null || seatingCapacity == "") {
            seatingCapacity = 0;
        }
        var BranchIsActive = 0;
        if ($('#BranchIsActiveEdit').is(":checked")) {
            BranchIsActive = 1;
        }

        var isValid = true;
        var Msge = "<ul>";

        if (branchName == null || branchName == "") {

            isValid = false;
            Msge += "<li>Branch Name is empty!</li>";
        }
        if (branchCode == null || branchCode == "") {
            isValid = false;
            Msge += "<li>Branch Code is empty!</li>";
        }
        if (branchIP == null || branchIP == "") {
            isValid = false;
            Msge += "<li>Branch ip is empty!</li>";
        }

        Msge += "</ul>";
        if (!isValid) {

            ShowErrorMsge(Msge);
        } else {
            //alert(playerId+playerName+playerIp);


            var data = {};
            data["branch"] = branchName;
            data["branchCode"] = branchCode;
            //data[ "branchGlobalRegion"] = branchGlobalRegion;
            //data["branchCountry"] = branchCountry;
            //data["branchLocalRegion"] = branchLocalRegion;
            //data["branchAreaId"] = branchArea;
            data["address"] = branchAddress;
            data["branchId"] = branchId;
            data["email1"] = branchEmail;
            //  data["branchLocationLong"] = branchLocationLong;
            //  data["branchLocationLat"] = branchLocationLat;
            data["avgWaitingTime"] = branchAvgWaitingTime;
            data["avgServingTime"] = branchAvgServingTime;
            data["isAct"] = BranchIsActive;
            data["level"] = 0;
            data["branchIp"] = branchIP;
            data["syncPort"] = syncPort;
            data["seatingCapacity"] = seatingCapacity;

            var submitData = $.ajax({
                url: "updateBranch",
                contentType: "application/json",
                data: JSON.stringify(data),
                dataType: 'json',
                timeout: 20000,
                type: 'POST'


            });
            submitData.done(function (json) {
                // pageReload();
                var message = "Updated";
                if (json.message === "success") {

                    //swal('Alert!', message, 'success')
                    swal({title: 'Alert!', text: message, type: "success"},
                            function () {
                                location.reload();
                            }
                    );
                    //   $('#myModal1').modal().hide();
                    //  location.reload(); 

                } else if (json.message === "FAIL") {

                    swal('Alert!', "Try again", 'error');
                }
            });
            //   $('#UserEditCancleBtn').click();
        }  //}
    }
</script>
<script>
//filter dataTable data according to branch
    function loadBranch() {



        var val = $('#branchChoser').val();
//            var str = document.URL;
//            var new_url = str.substr(0, 45);
        document.getElementById("btnBranch").href = '?branchId=' + val;
//         //document.getElementById("btnBranch").href = 'qmsportal/addCaSubGroup?branchId=' + val;
        document.getElementById("btnBranch").click();

        $('#branchChoser').val(val);
        // setBranchV(val);

    }

</script>




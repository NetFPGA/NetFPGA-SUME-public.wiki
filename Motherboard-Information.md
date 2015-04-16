This page lists motherboards that are tested - both failures and successes.

The motherboard selection can be important when using the PCIe interface on the NetFPGA-SUME card.

(Please add the release version used in testing)

<table>
    <tr>
        <td><b>Model</b></td>
        <td><b>CPU</b></td>
        <td><b>BIOS version</b></td>
        <td><b>Reported by</b></td>
        <td><b>Notes</b></td>
    </tr>
    <tr>
        <td><a href="http://www.asus.com/uk/Motherboards/Z87A/">ASUS 87A</a></td> 
        <td>Intel i7-4770 Haswell CPU @3.4GHz </td> 
      <td> 1609</td>
        <td> University of Cambridge </td>
        <td> </b>
</td>
    </tr>
    <tr>
        <td><a href="http://www.dell.com/uk/business/p/poweredge-r720/pd">Dell R720</a></td>  
       <td>Intel E5-2630 v2 (Ivy Bridge) @2.60GHz </td>     
        <td> </td>
        <td> UCL/University of Cambridge </td>
        <td>  </b>
</td>
    </tr>
</table>


These motherboards are known to be **incompatible** or have suffered some other sort of **failure**.

<table>
    <tr>
        <td><b>Model</b></td>
        <td><b>CPU</b></td>
        <td><b>Bios/Firmware version</b></td>
        <td><b>Reported by</b></td>
        <td><b>Details of failure</b></td>
    </tr>
    <tr>
        <td><a href="http://www.intel.com/p/en_US/support/highlights/server/sb-s2600ip">Intel S2600IP</a></td>  
      <td>Intel E5 Sandy Bridge</td>
       <td></td>
        <td> University of Cambridge </td>
        <td> Sandy bridge cores will only run as PCIe Gen.2. BIOS update did not eliminate the problem. Refer to <a href="http://www.intel.com/support/motherboards/server/sb/CS-033827.htm">Intel Errata</a> </b>
</td>
    </tr>
</table>
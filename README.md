package cloudsjf;
import java.text.DecimalFormat;
import java.util.*;
import org.cloudbus.cloudsim.*;
import org.cloudbus.cloudsim.core.CloudSim;
import org.cloudbus.cloudsim.provisioners.*;


public class CloudSJF {
    private static List<Cloudlet> cloudletList;
    private static List<Vm> vmList;


    public static void main(String[] args) {
        try {
            CloudSim.init(1, Calendar.getInstance(), false);
            Datacenter datacenter = createDatacenter("Datacenter_0");
            DatacenterBroker broker = new DatacenterBroker("Broker");
            int brokerId = broker.getId();


            vmList = new ArrayList<>();
            for (int i = 0; i < 2; i++) {
                Vm vm = new Vm(i, brokerId, 1000, 1, 2048, 1000, 10000, "Xen", new CloudletSchedulerSpaceShared());
                vmList.add(vm);
            }
            broker.submitVmList(vmList);


            cloudletList = new ArrayList<>();
            long[] lengths = {10000, 4000, 8000, 2000, 6000};
            UtilizationModel utilizationModel = new UtilizationModelFull();


            for (int i = 0; i < lengths.length; i++) {
                Cloudlet cloudlet = new Cloudlet(i, lengths[i], 1, 300, 300, utilizationModel, utilizationModel, utilizationModel);
                cloudlet.setUserId(brokerId);
                cloudletList.add(cloudlet);
            }


            Collections.sort(cloudletList, Comparator.comparingLong(Cloudlet::getCloudletLength));


            System.out.println("Cloudlets after SJF scheduling:");
            for (Cloudlet c : cloudletList)
                System.out.println("Cloudlet " + c.getCloudletId() + " Length = " + c.getCloudletLength());


            broker.submitCloudletList(cloudletList);
            CloudSim.startSimulation();
            CloudSim.stopSimulation();


            List<Cloudlet> newList = broker.getCloudletReceivedList();
            printCloudletList(newList);
            Log.printLine("SJF Scheduling Simulation Finished!");


        } catch (Exception e) {
            e.printStackTrace();
            Log.printLine("Simulation terminated due to an error.");
        }
    }


    private static Datacenter createDatacenter(String name) {
        List<Host> hostList = new ArrayList<>();
        List<Pe> peList = new ArrayList<>();
        int mips = 1000;
        peList.add(new Pe(0, new PeProvisionerSimple(mips)));


        Host host = new Host(0, new RamProvisionerSimple(8192), new BwProvisionerSimple(10000), 1000000, peList, new VmSchedulerTimeShared(peList));
        hostList.add(host);


        DatacenterCharacteristics characteristics = new DatacenterCharacteristics("x86", "Linux", "Xen", hostList, 10.0, 3.0, 0.05, 0.001, 0.0);


        try {
            return new Datacenter(name, characteristics, new VmAllocationPolicySimple(hostList), new LinkedList<Storage>(), 0);
        } catch (Exception e) {
            e.printStackTrace();
            return null;
        }
    }


    private static void printCloudletList(List<Cloudlet> list) {
        Log.printLine("\n========== OUTPUT ==========");
        Log.printLine("Cloudlet ID\tSTATUS\tVM ID\tTime\tStart Time\tFinish Time");
        DecimalFormat dft = new DecimalFormat("###.##");


        for (Cloudlet c : list) {
            if (c.getCloudletStatus() == Cloudlet.SUCCESS) {
                Log.printLine(c.getCloudletId() + "\tSUCCESS\t" + c.getVmId() + "\t" + dft.format(c.getActualCPUTime()) + "\t" + dft.format(c.getExecStartTime()) + "\t" + dft.format(c.getFinishTime()));
            }
        }
    }
}

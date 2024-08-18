#include <iostream>
#include <vector>
#include <string>

class Instruction {
public:
    std::string name;
    int currentStage;

    Instruction(const std::string& name) : name(name), currentStage(0) {}

    void advanceStage() {
        if (currentStage < 5) {
            currentStage++;
        }
    }

    bool isCompleted() const {
        return currentStage == 5;
    }

    void printStatus(int cycle) const {
        static const char* stages[] = { "IF", "ID", "EX", "MEM", "WB" };
        if (currentStage > 0 && currentStage <= 5) {
            std::cout << "Cycle " << cycle << ": " << name << " in " << stages[currentStage - 1] << " stage.\n";
        }
    }
};

int main() {
    std::vector<Instruction> instructions = {
        Instruction("I1"),
        Instruction("I2"),
        Instruction("I3"),
        Instruction("I4")
    };

    int cycle = 1;
    bool allCompleted = false;

    while (!allCompleted) {
        allCompleted = true;
        for (auto& instr : instructions) {
            if (!instr.isCompleted()) {
                instr.printStatus(cycle);
                instr.advanceStage();
                allCompleted = false;
            }
        }
        cycle++;
        std::cout << "---------------------\n";
    }

    std::cout << "All instructions completed in " << cycle - 1 << " cycles.\n";
    return 0;
}
代码说明
Instruction 类：表示一条指令，每条指令有一个名称和一个当前阶段（currentStage）。
advanceStage 方法：用于将指令推进到下一个流水线阶段。
isCompleted 方法：判断指令是否已经完成（到达第5阶段WB）。
printStatus 方法：在每个周期打印指令的当前状态。
流水线执行过程
该代码模拟了4条指令（I1, I2, I3, I4）的执行，使用5级流水线（IF, ID, EX, MEM, WB）。在每个周期中，每条指令都会进入下一个阶段，并打印当前的执行状态。整个过程将持续到所有指令都完成执行。